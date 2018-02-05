package com.huawei.netcare.hBase;

import java.io.IOException;
import java.util.ArrayList;
import java.util.Collection;
import java.util.Collections;
import java.util.LinkedList;
import java.util.List;

import org.apache.hadoop.hbase.Cell;
import org.apache.hadoop.hbase.CellUtil;
import org.apache.hadoop.hbase.HColumnDescriptor;
import org.apache.hadoop.hbase.HTableDescriptor;
import org.apache.hadoop.hbase.TableName;
import org.apache.hadoop.hbase.client.Delete;
import org.apache.hadoop.hbase.client.Get;
import org.apache.hadoop.hbase.client.Put;
import org.apache.hadoop.hbase.client.Result;
import org.apache.hadoop.hbase.client.ResultScanner;
import org.apache.hadoop.hbase.client.Scan;
import org.apache.hadoop.hbase.client.Table;
import org.apache.hadoop.hbase.filter.BinaryComparator;
import org.apache.hadoop.hbase.filter.CompareFilter.CompareOp;
import org.apache.hadoop.hbase.filter.Filter;
import org.apache.hadoop.hbase.filter.FilterList;
import org.apache.hadoop.hbase.filter.FilterList.Operator;
import org.apache.hadoop.hbase.filter.KeyOnlyFilter;
import org.apache.hadoop.hbase.filter.PrefixFilter;
import org.apache.hadoop.hbase.filter.RowFilter;
import org.apache.hadoop.hbase.filter.SubstringComparator;
import org.apache.hadoop.hbase.util.Bytes;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import com.huawei.netcare.hBase.exception.NetCareException;
import com.huawei.netcare.lib.util.CodeCCUtils;


public class HTable
{
    private static final Logger LOG = LoggerFactory.getLogger(HTable.class);
    
    public static final String DEFAULT_FAMILY = "cf1";
    
    private static final int DEFAULT_CACHE_SIZE = 2000;
    
    //数据TTL时间，默认6个月
    private static final int DEFAULT_LIVE_TIME = 15552000;
    
    //    private static final int DEFAULT_MAX_ROWS=10000;
    
    private Table table;
    
    private TableName tableName;
    
    private boolean reverse = false;
    
    /**
     * @param tableName
     * @throws IOException
     */
    public HTable(String tableName) throws IOException
    {
        this.tableName = TableName.valueOf(tableName);
        
        //初始化时检查表是否在hbase中存在，若存在则连接该表。
        //下面代码等价于isExist方法，此处为了解决CodeDex安全漏洞。
        boolean flag = false;
        try
        {
            if (HBaseUtil.isTableExist(this.tableName))
            {
                flag = true;
            }
        }
        catch (IOException e)
        {
            CodeCCUtils.errorLog(LOG, "Failed to get Hbase Table.", e);
        }
        
        if (flag)
        {
            table = HBaseUtil.getTable(this.tableName);
        }
        else
        {
            table = null;
        }
    }
    
    public HTable create() throws NetCareException
    {
        return create(0, DEFAULT_FAMILY);
    }
    
    public HTable create(int liveTime) throws NetCareException
    {
        return create(liveTime, DEFAULT_FAMILY);
    }
    
    public HTable create(String... columnFamilies) throws NetCareException
    {
        return create(0, columnFamilies);
    }
    
    /**
     * @param columnFamilies
     * @return
     * @throws NetCareException
     */
    public HTable create(int liveTime, String... columnFamilies) throws NetCareException
    {
        if (table != null)
        {
            return this;
        }
        else
        {
            try
            {
                if (columnFamilies.length > 0)
                {
                    HTableDescriptor desc = new HTableDescriptor(tableName);
                    for (String family : columnFamilies)
                    {
                        HColumnDescriptor hColumnDescriptor = new HColumnDescriptor(family);
                        if (liveTime == 0)
                        {
                            hColumnDescriptor.setTimeToLive(DEFAULT_LIVE_TIME);
                        }
                        else if (liveTime > 0)
                        {
                            hColumnDescriptor.setTimeToLive(liveTime);
                        }
                        desc.addFamily(hColumnDescriptor);
                    }
                    HBaseUtil.createTable(desc);
                    table = HBaseUtil.getTable(this.tableName);
                }
                else
                {
                    throw new NetCareException("Column Family cannot be empty! At least 1 Column Family needed.");
                }
            }
            catch (IOException e)
            {
                table = null;
                throw new NetCareException("Error occured during create table with column Families ["
                    + String.join(",", columnFamilies) + "].", e);
            }
            return this;
        }
    }
    
    /**删除当前表
     * @return true删除成功，false删除失败。
     */
    public boolean delete()
    {
        boolean flag = false;
        try
        {
            HBaseUtil.deleteTable(tableName);
            if (!HBaseUtil.isTableExist(tableName))
            {
                flag = true;
                table = null;
            }
        }
        catch (IOException e)
        {
            CodeCCUtils.errorLog(LOG, "Fetch Hbase table failed.", e);
        }
        return flag;
    }
    
    /**
     * @param row
     * @return
     * @throws NetCareException
     */
    public HTable add(NetCareRow row) throws NetCareException
    {
        try
        {
            table.put(addOneRow(row));
        }
        catch (IOException e)
        {
            throw new NetCareException("Error occured during insert one recored to the table.", e);
        }
        return this;
    }
    
    /**
     * @param row
     * @return
     */
    private Put addOneRow(NetCareRow row)
    {
        Put put = new Put(row.getRowKey());
        if (row.getLiveTime() > 0l)
        {
            put.setTTL(row.getLiveTime());
        }
        row.getColumnFamilies().forEach(family -> {
            family.getValues().forEach((key, value) -> {
                put.addColumn(family.getName(), Bytes.toBytes(key), Bytes.toBytes(value));
            });
        });
        return put;
    }
    
    /**
     * @param rows
     * @return
     * @throws NetCareException
     */
    public HTable add(Collection<? extends NetCareRow> rows) throws NetCareException
    {
        try
        {
            List<Put> puts = new LinkedList<>();
            rows.forEach(row -> puts.add(addOneRow(row)));
            table.put(puts);
        }
        catch (IOException e)
        {
            throw new NetCareException("Error occured during batch insert recoreds to the table.", e);
        }
        return this;
    }
    
    /**
     * @param row
     * @return
     * @throws NetCareException
     */
    public HTable remove(NetCareRow row) throws NetCareException
    {
        return remove(row.getRowKeyAsString());
    }
    
    public HTable remove(Iterable<String> rowKeys) throws NetCareException
    {
        try
        {
            List<Delete> deletes = new LinkedList<>();
            rowKeys.forEach(key -> {
                deletes.add(new Delete(Bytes.toBytes(key)));
            });
            table.delete(deletes);
        }
        catch (IOException e)
        {
            throw new NetCareException("Error occured during batch remove.", e);
        }
        return this;
    }
    
    /**
     * @param rowKey
     * @return
     * @throws NetCareException
     */
    public HTable remove(String rowKey) throws NetCareException
    {
        try
        {
            Delete delete = new Delete(Bytes.toBytes(rowKey));
            table.delete(delete);
        }
        catch (IOException e)
        {
            throw new NetCareException("Error occured during remove Row by row key =  " + rowKey, e);
        }
        return this;
    }
    
    /**
     * @param rowKey
     * @return
     * @throws NetCareException
     */
    public NetCareRow get(String rowKey) throws NetCareException
    {
        NetCareRow value = null;
        try
        {
            Get getter = new Get(Bytes.toBytes(rowKey));
            Result result = table.get(getter);
            if (result != null && !result.isEmpty())
            {
                NetCareRow row = new NetCareRow(this, new ColumnFamily(DEFAULT_FAMILY));
                row.setRowKeyByString(rowKey);
                List<Cell> cells = result.listCells();
                if (null != cells)
                {
                    cells.forEach(cell -> {
                        row.put(Bytes.toString(CellUtil.cloneQualifier(cell)),
                            Bytes.toString(CellUtil.cloneValue(cell)));
                    });
                    value = row;
                }
            }
        }
        catch (IOException e)
        {
            throw new NetCareException("Error occured during get data by rowkey: " + rowKey, e);
        }
        return value;
    }
    
    /**
     * @param startRowKey
     * @param endRowKey
     * @return
     */
    public List<NetCareRow> getRange(String startRowKey, String endRowKey)
    {
        List<NetCareRow> returnValue = null;
        try
        {
            Scan scanner = new Scan(Bytes.toBytes(startRowKey));
            if (null != endRowKey)
            {
                scanner.setStopRow(Bytes.toBytes(endRowKey));
            }
            returnValue = fetchData(scanner);
        }
        catch (IOException e)
        {
            CodeCCUtils.errorLog(LOG, "Fetch data from hbase failed.", e);
        }
        return returnValue;
    }
    
    public List<NetCareRow> getRange(String startRowKey)
    {
        return getRange(startRowKey, null);
    }
    
    private List<NetCareRow> fetchData(Scan scanner) throws IOException
    {
        return fetchData(scanner, -1);
    }
    
    private List<NetCareRow> fetchData(Scan scanner, long pageSize) throws IOException
    {
        //设置方向，默认为正向。
        scanner.setReversed(reverse);
        scanner.setCaching(DEFAULT_CACHE_SIZE);
        ResultScanner results = table.getScanner(scanner);
        List<NetCareRow> values = new LinkedList<>();
        Result result = null;
        while ((result = results.next()) != null && pageSize != 0)
        {
            if (!result.isEmpty())
            {
                NetCareRow row = new NetCareRow(this, new ColumnFamily(DEFAULT_FAMILY));
                row.setRowKeyByString(Bytes.toString(result.getRow()));
                List<Cell> cells = result.listCells();
                if (null != cells)
                {
                    cells.forEach(cell -> {
                        row.put(Bytes.toString(CellUtil.cloneQualifier(cell)),
                            Bytes.toString(CellUtil.cloneValue(cell)));
                    });
                    values.add(row);
                }
                pageSize--;
            }
        }
        return values;
    }
    
    /**
     * @param startRowKey
     * @param maxRows
     * @return
     */
    public List<NetCareRow> getRange(String startRowKey, long maxRows)
    {
        return getRange(startRowKey, maxRows, null);
    }
    
    public List<NetCareRow> getRange(String startRowKey, long maxRows, Filter filterList)
    {
        return getRange(startRowKey, null, maxRows, filterList);
    }
    
    public List<NetCareRow> getRange(String startRowKey, String endRowKey, long maxRows, Filter filterList)
    {
        List<NetCareRow> returnValue = null;
        try
        {
            Scan scanner = new Scan(Bytes.toBytes(startRowKey));
            if (null != endRowKey)
            {
                scanner.setStopRow(Bytes.toBytes(endRowKey));
            }
            if (null != filterList)
            {
                scanner.setFilter(filterList);
            }
            returnValue = fetchData(scanner, maxRows);
        }
        catch (IOException e)
        {
            CodeCCUtils.errorLog(LOG, "Fetch data from hbase failed.", e);
        }
        return returnValue;
    }
    
    /**
     * @param maxRows
     * @return
     */
    public List<NetCareRow> getRange(int maxRows)
    {
        return getRange(maxRows, null);
    }
    
    /**
     * @param maxRows
     * @param filterList
     * @return
     */
    public List<NetCareRow> getRange(long maxRows, Filter filterList)
    {
        List<NetCareRow> returnValue = null;
        try
        {
            Scan scanner = new Scan();
            if (null != filterList)
            {
                scanner.setFilter(filterList);
            }
            returnValue = fetchData(scanner, maxRows);
        }
        catch (IOException e)
        {
            CodeCCUtils.errorLog(LOG, "Fetch data from hbase failed.", e);
        }
        return returnValue;
    }
    
    /**
     * @param partialKey
     * @return
     */
    public List<NetCareRow> getByPartialKey(String partialKey)
    {
        return getByPartialKey(partialKey, null);
    }
    
    public List<NetCareRow> getByPartialKey(String partialKey, Filter filterList)
    {
        List<NetCareRow> returnValue = null;
        try
        {
            Scan scanner = new Scan();
            Filter filter = new RowFilter(CompareOp.EQUAL, new SubstringComparator(partialKey));
            FilterList combine = new FilterList(Operator.MUST_PASS_ALL, filter);
            if (null != filterList)
            {
                combine.addFilter(filterList);
            }
            scanner.setFilter(combine);
            returnValue = fetchData(scanner);
        }
        catch (IOException e)
        {
            CodeCCUtils.errorLog(LOG, "Get row from hbase by partial key Failed.", e);
        }
        return returnValue;
    }
    
    /**
     * @param rowKey
     * @param column
     * @return
     */
    public String get(String rowKey, String column)
    {
        String value = null;
        try
        {
            Get getter = new Get(Bytes.toBytes(rowKey));
            getter.addColumn(Bytes.toBytes(DEFAULT_FAMILY), Bytes.toBytes(column));
            Result result = table.get(getter);
            if (result != null && !result.isEmpty())
            {
                Cell cell = result.getColumnLatestCell(Bytes.toBytes(DEFAULT_FAMILY), Bytes.toBytes(column));
                if (null != cell)
                {
                    value = Bytes.toString(CellUtil.cloneValue(cell));
                }
            }
        }
        catch (IOException e)
        {
            CodeCCUtils.errorLog(LOG, "Get specific row from hbase failed.", e);
        }
        return value;
    }
    
    public NetCareRow getEmptyRow()
    {
        return new NetCareRow(this, new ColumnFamily(DEFAULT_FAMILY));
    }
    
    public boolean isExist()
    {
        boolean flag = false;
        try
        {
            if (HBaseUtil.isTableExist(tableName))
            {
                flag = true;
            }
        }
        catch (IOException e)
        {
            CodeCCUtils.errorLog(LOG, "Failed to get Hbase Table!", e);
        }
        return flag;
    }
    
    /**
     * 根据输入的参数，获取到最近的记录的rowkey
     * @param param  查询参数
     * @param direction  方向
     * @return
     * @throws IOException 
     */
    public String getRowKey(String param, String direction) throws IOException
    {
        Scan scan = new Scan();
        KeyOnlyFilter keyOnlyFilter = new KeyOnlyFilter();
        RowFilter upRowFilter = new RowFilter(CompareOp.GREATER_OR_EQUAL, new BinaryComparator(Bytes.toBytes(param)));
        RowFilter downRowFilter = new RowFilter(CompareOp.LESS_OR_EQUAL, new BinaryComparator(Bytes.toBytes(param)));
        int rowCount = 0;
        for (int i = 0; i < 10; i++)
        {
            FilterList filterList = new FilterList();
            Filter prefixFilter = new PrefixFilter(Bytes.toBytes(param.substring(0, param.length() - i - 3)));
            filterList.addFilter(prefixFilter);
            filterList.addFilter(keyOnlyFilter);
            
            if (i != 0)
            {
                if ("down".equals(direction))
                {
                    filterList.addFilter(downRowFilter);
                }
                else
                {
                    filterList.addFilter(upRowFilter);
                }
            }
            scan.setFilter(filterList);
            scan.setCaching(DEFAULT_CACHE_SIZE);
            ResultScanner resultScanner = table.getScanner(scan);
            
            List<String> rowkeyList = new ArrayList<>();
            for (Result result : resultScanner)
            {
                List<Cell> cells = result.listCells();
                if (null != cells)
                {
                    rowCount++;
                    cells.forEach(cell -> {
                        rowkeyList.add(Bytes.toString(cell.getRowArray(), cell.getRowOffset(), cell.getRowLength()));
                    });
                }
            }
            //rowCount>0表示有结果集
            if (rowCount > 0)
            {
                if ("down".equals(direction))
                {
                    if (rowkeyList.size() > 1)
                    {
                        return Collections.max(rowkeyList);
                    }
                    else
                    {
                        return rowkeyList.get(0);
                    }
                }
                else
                {
                    
                    if (rowkeyList.size() > 1)
                    {
                        return Collections.min(rowkeyList);
                    }
                    else
                    {
                        return rowkeyList.get(0);
                    }
                }
            }
        }
        return null;
    }
    
    /**有隐患。不建议使用该方法，发布前会移除。
     * 请使用getRange(String startRowKey, String endRowKey, Filter filterList)替代。
     * @param startRowKey
     * @param endRowKey
     * @param filterList
     * @return
     * @throws IOException
     */
    @Deprecated
    public List<NetCareRow> getRangeByFilter(String startRowKey, String endRowKey, FilterList filterList)
        throws IOException
    {
        return getRange(startRowKey, endRowKey, filterList);
    }
    
    /**
     * @param startRowKey
     * @param endRowKey
     * @param filter
     * @return
     * @throws IOException
     */
    public List<NetCareRow> getRange(String startRowKey, String endRowKey, Filter filter)
    {
        List<NetCareRow> returnValue = null;
        Scan scan = new Scan();
        if (null != startRowKey)
        {
            scan.setStartRow(Bytes.toBytes(startRowKey));
        }
        if (null != endRowKey)
        {
            scan.setStopRow(Bytes.toBytes(endRowKey));
        }
        scan.setFilter(filter);
        try
        {
            returnValue = fetchData(scan);
        }
        catch (IOException e)
        {
            CodeCCUtils.errorLog(LOG, "Fetch data from hbase failed.", e);
        }
        return returnValue;
    }
    
    public HTable setDirection(boolean reverse)
    {
        this.reverse = reverse;
        return this;
    }
    
    public void close() throws IOException
    {
        table.close();
    }
    
}
