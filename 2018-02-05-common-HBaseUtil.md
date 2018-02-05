package com.huawei.netcare.hBase;

import java.io.IOException;
import org.apache.hadoop.hbase.HTableDescriptor;
import org.apache.hadoop.hbase.TableName;
import org.apache.hadoop.hbase.client.Admin;
import org.apache.hadoop.hbase.client.Connection;
import org.apache.hadoop.hbase.client.Table;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import com.huawei.netcare.lib.util.CodeCCUtils;
import com.huawei.netcare.lite.common.util.FI.LoginUtil;

public class HBaseUtil
{
    private static final Logger LOG = LoggerFactory.getLogger(HBaseUtil.class);
    
    // 声明静态配置
    private static Connection conn = null;
    
    private static Admin admin = null;
    
    public static void initDefault()
    {
    	conn = LoginUtil.connect();
    }
    
    protected static Admin getAdmin() throws IOException
    {
        if (null == admin)
        {
            admin = conn.getAdmin();
        }
        return admin;
    }
    
    protected static Table getTable(TableName tableName) throws IOException
    {
        return conn.getTable(tableName);
    }
    
    protected static boolean isTableExist(TableName tableName) throws IOException
    {
        return getAdmin().tableExists(tableName);
    }
    
    protected static void createTable(HTableDescriptor desc) throws IOException
    {
        getAdmin().createTable(desc);
    }
    
    protected static void disableTable(TableName tableName) throws IOException
    {
        getAdmin().disableTable(tableName);
    }
    
    protected static void enableTable(TableName tableName) throws IOException
    {
        getAdmin().enableTable(tableName);
    }
    
    protected static void deleteTable(TableName tableName) throws IOException
    {
        disableTable(tableName);
        getAdmin().deleteTable(tableName);
    }
}