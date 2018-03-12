package com.huawei.netcare.lite.fn.wd.utils;

import java.io.UnsupportedEncodingException;
import java.net.UnknownHostException;
import java.text.ParseException;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.apache.commons.collections.CollectionUtils;
import org.apache.commons.lang.StringUtils;
import org.apache.poi.common.usermodel.HyperlinkType;
import org.apache.poi.hssf.usermodel.HSSFCellStyle;
import org.apache.poi.hssf.usermodel.HSSFFont;
import org.apache.poi.hssf.usermodel.HSSFRow;
import org.apache.poi.hssf.usermodel.HSSFTextbox;
import org.apache.poi.hssf.usermodel.HSSFWorkbook;
import org.apache.poi.hssf.util.HSSFColor;
import org.apache.poi.ss.usermodel.Cell;
import org.apache.poi.ss.usermodel.CreationHelper;
import org.apache.poi.ss.usermodel.Hyperlink;
import org.apache.poi.ss.usermodel.RichTextString;
import org.apache.poi.ss.usermodel.Sheet;
import org.apache.poi.ss.usermodel.Workbook;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import com.huawei.netcare.lib.util.CodeCCUtils;

/**
 不同下载表格不同
 */
public class ExcelExportUtils
{
    private static final String baseUrl = "/html/WdmSubhealthyUI";
    
    private static final Logger LOG = LoggerFactory.getLogger(ExcelExportUtils.class);
    
    public static Workbook exportExcel(String type, String locale, HttpServletRequest request,
        HttpServletResponse response, List<Map<String, Object>> list, String[] title, String fileName)
        throws UnsupportedEncodingException, ParseException, UnknownHostException
    {
        response.setCharacterEncoding("utf-8");
        response.reset();
        response.setContentType("application/OCTET-STREAM;charset=utf-8");
        response.setHeader("pragma", "no-cache");
        // 不同版本的浏览器访问
        adapt2differentBrowsers(locale, request, response, fileName);
        //对亚健康和处理结果字段转义
        //下载文件中亚健康和故障字段转义
        translateColumn(locale, list);
        
        // WritableWorkbook workbook = Workbook.createWorkbook(excleFile);
        Workbook workbook = new HSSFWorkbook();
        Sheet sheet = workbook.createSheet("sheet");
        
        // 第一列的style,后面列就freestyle了
        HSSFCellStyle style = (HSSFCellStyle) workbook.createCellStyle();
        HSSFFont font = (HSSFFont) workbook.createFont();
        // 设置字体大小
        font.setFontHeightInPoints((short) 10);
        // 设置为Times New Roman
        font.setFontName("Times New Roman");
        // 设置粗体
        font.setBold(true);
        // 将字体加入到样式对象
        style.setFont(font);
        style.setWrapText(false);
        // 超链接的freestyle
        HSSFCellStyle hlinkStyle = (HSSFCellStyle) workbook.createCellStyle();
        HSSFFont hlinkFont = (HSSFFont) workbook.createFont();
        hlinkFont.setUnderline(HSSFFont.U_SINGLE);
        hlinkFont.setColor(HSSFColor.BLUE.index);
        hlinkStyle.setFont(hlinkFont);
        HSSFRow rowOne = (HSSFRow) sheet.createRow(0);
        rowOne.setHeightInPoints(15);
        
        switch (type)
        {
            case "fec":
                // fec 类型的excel导出
                fecTypeToExcelExport(request, list, title, workbook, sheet, style, hlinkStyle, rowOne);
                break;
            case "ots":
                for (int i = 0; i < title.length; i++)
                {
                    boolean flagTitle = (i > 1 && i != 4 && i != 5 && i != 6);
                    if (flagTitle)
                    {
                        sheet.setColumnWidth(i, 10000);
                    }
                    Cell cell = rowOne.createCell(i);
                    cell.setCellStyle(style);
                    cell.setCellValue(title[i]);
                }
                
                for (int i = 0; i < list.size(); i++)
                {
                    otsCellAssignment(request, list, workbook, sheet, hlinkStyle, i);
                }
                break;
            case "sfp":
                for (int i = 0; i < title.length; i++)
                {
                    if (i > 1 && i != 4)
                    {
                        sheet.setColumnWidth(i, 10000);
                    }
                    Cell cell = rowOne.createCell(i);
                    cell.setCellStyle(style);
                    cell.setCellValue(title[i]);
                }
                for (int i = 0; i < list.size(); i++)
                {
                    sfpCellAssignment(request, list, workbook, sheet, hlinkStyle, i);
                    
                }
                break;
            case "link":
                // fec 类型的excel导出
                for (int i = 0; i < title.length; i++)
                {
                    boolean flagTitle = (i > 1 && i != 5 && i != 6 && i != 7 && i != 8);
                    if (flagTitle)
                    {
                        sheet.setColumnWidth(i, 10000);
                    }
                    Cell cell = rowOne.createCell(i);
                    cell.setCellStyle(style);
                    cell.setCellValue(title[i]);
                }
                for (int i = 0; i < list.size(); i++)
                {
                    
                    linkCellAssignment(request, list, workbook, sheet, hlinkStyle, i);
                    
                }
                break;
            case "tunnel":
                for (int i = 0; i < title.length; i++)
                {
                    boolean flagTitle = (i > 1 && i != 5 && i != 6 && i != 7 && i != 8);
                    if (flagTitle)
                    {
                        sheet.setColumnWidth(i, 10000);
                    }
                    Cell cell = rowOne.createCell(i);
                    cell.setCellStyle(style);
                    cell.setCellValue(title[i]);
                }
                
                for (int i = 0; i < list.size(); i++)
                {
                    tunnelCellAssignment(request, list, workbook, sheet, hlinkStyle, i);
                }
                break;
            case "pw":
                for (int i = 0; i < title.length; i++)
                {
                    boolean flagTitle = (i > 1 && i != 5);
                    if (flagTitle)
                    {
                        sheet.setColumnWidth(i, 10000);
                    }
                    Cell cell = rowOne.createCell(i);
                    cell.setCellStyle(style);
                    cell.setCellValue(title[i]);
                }
                
                for (int i = 0; i < list.size(); i++)
                {
                    pwCellAssignment(request, list, workbook, sheet, hlinkStyle, i);
                }
                break;
            default:
                break;
            
        }
        return workbook;
    }
    
    private static void translateColumn(String locale, List<Map<String, Object>> list)
    {
        if (!"zh".equals(locale))
        {
            for (Map<String, Object> rank : list)
            {
                String risklevel = rank.get("risklevel") + "";
                if (StringUtils.equalsIgnoreCase("亚健康", risklevel))
                {
                    rank.put("risklevel", "subhealth");
                }
                else if (StringUtils.equalsIgnoreCase("故障", risklevel))
                {
                    rank.put("risklevel", "fault");
                }
                else
                {
                    rank.put("risklevel", "health");
                }
            }
        }
        else
        {
            for (Map<String, Object> rank : list)
            {
                String processresult = rank.get("processresult") + "";
                if (StringUtils.equalsIgnoreCase("Processing", processresult))
                {
                    rank.put("processresult", "处理中");
                }
                else if (StringUtils.equalsIgnoreCase("Processed", processresult))
                {
                    rank.put("processresult", "已处理");
                }
                else if (StringUtils.equalsIgnoreCase("Pending", processresult))
                {
                    rank.put("processresult", "未处理");
                }
            }
        }
    }
    
    private static void fecTypeToExcelExport(HttpServletRequest request, List<Map<String, Object>> list, String[] title,
        Workbook workbook, Sheet sheet, HSSFCellStyle style, HSSFCellStyle hlinkStyle, HSSFRow rowOne)
        throws ParseException, UnknownHostException
    {
        for (int i = 0; i < title.length; i++)
        {
            if (i > 1 && i != 5 && i != 6 && i != 7 && i != 8)
            {
                sheet.setColumnWidth(i, 10000);
            }
            Cell cell = rowOne.createCell(i);
            cell.setCellStyle(style);
            cell.setCellValue(title[i]);
        }
        for (int i = 0; i < list.size(); i++)
        {
            fecCellAssignment(request, list, workbook, sheet, hlinkStyle, i);
        }
    }
    
    private static void adapt2differentBrowsers(String locale, HttpServletRequest request, HttpServletResponse response,
        String fileName) throws UnsupportedEncodingException
    {
        // 点击导出excle按钮时候页面显示的默认名称
        String browserType = request.getHeader("User-Agent");
        if (StringUtils.isEmpty(browserType))
        {
            CodeCCUtils.errorLog(LOG, "request is illeagl");
            throw new RuntimeException("browser is illeagl");
        }
        if (browserType.contains("Firefox"))
        {
            // 火狐浏览器
            fileName =  new String(fileName.getBytes("UTF-8"), "ISO8859-1") ;
        }
        else if (browserType.contains("Chrome")) // 谷歌
        {
            if ("zh".equals(locale))
            {
                fileName = new String(fileName.getBytes("gb2312"), "ISO8859-1");
            }
            else
            {
                fileName = new String(fileName.getBytes("UTF-8"), "iso-8859-1");
            }
        } // IE
        else
        {
            fileName = new String(fileName.getBytes("gb2312"), "ISO8859-1");
        }
        //ESAPI.httpUtilities().setHeader("Content-Disposition", "attachment;filename=\"" + fileName + ".xls\"");
        response.addHeader("Content-Disposition", "attachment;filename=\"" + fileName + ".xls\"");
    }
    
    /**
     * @param request
     * @param list
     * @param workbook
     * @param sheet
     * @param hlinkStyle
     * @param i
     * @throws ParseException
     * @throws UnknownHostException
     * fec业务处理表格单元格数据
     */
    private static void fecCellAssignment(HttpServletRequest request, List<Map<String, Object>> list, Workbook workbook,
        Sheet sheet, HSSFCellStyle hlinkStyle, int i) throws ParseException, UnknownHostException
    {
        Map<String, Object> rank = list.get(i);
        
        HSSFRow row = (HSSFRow) sheet.createRow(i + 1);
        
        Cell cell0 = row.createCell(0);
        cell0.setCellValue(i + 1);
        
        Cell cell1 = row.createCell(1);
        cell1.setCellValue((String) rank.get("date"));
        
        Cell cell2 = row.createCell(2);
        cell2.setCellValue((String) rank.get("trailname"));
        
        Cell cell3 = row.createCell(3);
        cell3.setCellValue((String) rank.get("startresourcename"));
        
        Cell cell4 = row.createCell(4);
        cell4.setCellValue((String) rank.get("endresourcename"));
        
        Cell cell5 = row.createCell(5);
        cell5.setCellValue((String) rank.get("liuliang"));
        
        Cell cell6 = row.createCell(6);
        cell6.setCellValue((String) rank.get("risklevel"));
        
        Cell cell7 = row.createCell(7);
        cell7.setCellValue((String) rank.get("steadyvalue"));
        
        Cell cell8 = row.createCell(8);
        cell8.setCellValue((String) rank.get("maxdeviation"));
        
        Cell cell9 = row.createCell(9);
        cell9.setCellStyle(hlinkStyle);
        Hyperlink link1 = cell9.getHyperlink();
        if (null == link1)
        {
            CreationHelper creationHelper = workbook.getCreationHelper();
            link1 = creationHelper.createHyperlink(HyperlinkType.URL);
            creationHelper = null;
        }
        // 超链接的指向地址
        String linkStr = (rank.get("link") + "").replace(' ', '/');
        link1.setAddress(concatLink(TypeConstant.TYPE_FEC, request, linkStr));
        cell9.setHyperlink(link1);
        // cell上显示的值
        cell9.setCellValue(concatLink(TypeConstant.TYPE_FEC, request, linkStr));
        
        Cell cell10 = row.createCell(10);
        cell10.setCellStyle(hlinkStyle);
        Hyperlink link2 = cell10.getHyperlink();
        if (null == link2)
        {
            CreationHelper creationHelper1 = workbook.getCreationHelper();
            link2 = creationHelper1.createHyperlink(HyperlinkType.URL);
            creationHelper1 = null;
        }
        // 超链接的指向地址
        
        link2.setAddress(
            concatLinkTrend(TypeConstant.TYPE_FEC, request, (rank.get("trendanalysis") + "").replace(' ', '/')));
        cell10.setHyperlink(link2);
        // cell上显示的值
        cell10.setCellValue(
            concatLinkTrend(TypeConstant.TYPE_FEC, request, (rank.get("trendanalysis") + "").replace(' ', '/')));
        
        Cell cell11 = row.createCell(11);
        cell11.setCellValue((String) rank.get("processresult"));
    }
    
    /**
     * @param request
     * @param list
     * @param workbook
     * @param sheet
     * @param hlinkStyle
     * @param i
     * @throws ParseException
     * @throws UnknownHostException
     * ots业务处理表格单元格数据
     */
    private static void otsCellAssignment(HttpServletRequest request, List<Map<String, Object>> list, Workbook workbook,
        Sheet sheet, HSSFCellStyle hlinkStyle, int i) throws ParseException, UnknownHostException
    {
        Map<String, Object> rank = list.get(i);
        HSSFRow row = (HSSFRow) sheet.createRow(i + 1);
        
        Cell cell0 = row.createCell(0);
        cell0.setCellValue(i + 1);
        
        Cell cell1 = row.createCell(1);
        cell1.setCellValue((String) rank.get("date"));
        
        Cell cell2 = row.createCell(2);
        cell2.setCellValue((String) rank.get("startshelfname"));
        
        Cell cell3 = row.createCell(3);
        cell3.setCellValue((String) rank.get("endshelfname"));
        
        Cell cell4 = row.createCell(4);
        cell4.setCellValue((String) rank.get("risklevel"));
        
        Cell cell5 = row.createCell(5);
        cell5.setCellValue((String) rank.get("steadyvalue"));
        
        Cell cell6 = row.createCell(6);
        cell6.setCellValue((String) rank.get("maxdeviation"));
        
        Cell cell7 = row.createCell(7);
        cell7.setCellStyle(hlinkStyle);
        Hyperlink link1 = cell7.getHyperlink();
        if (null == link1)
        {
            CreationHelper creationHelper = workbook.getCreationHelper();
            link1 = creationHelper.createHyperlink(HyperlinkType.URL);
            creationHelper = null;
        }
        // 超链接的指向地址
        String linkStr = (rank.get("link") + "").replace(' ', '/');
        link1.setAddress(concatLink(TypeConstant.TYPE_OTS, request, linkStr));
        cell7.setHyperlink(link1);
        // cell上显示的值
        cell7.setCellValue(concatLink(TypeConstant.TYPE_OTS, request, linkStr));
        
        Cell cell8 = row.createCell(8);
        cell8.setCellStyle(hlinkStyle);
        Hyperlink link2 = cell8.getHyperlink();
        if (null == link2)
        {
            CreationHelper creationHelper1 = workbook.getCreationHelper();
            link2 = creationHelper1.createHyperlink(HyperlinkType.URL);
            creationHelper1 = null;
        }
        // 超链接的指向地址
        link2.setAddress(
            concatLinkTrend(TypeConstant.TYPE_OTS, request, (rank.get("trendanalysis") + "").replace(' ', '/')));
        cell8.setHyperlink(link2);
        // cell上显示的值
        cell8.setCellValue(
            concatLinkTrend(TypeConstant.TYPE_OTS, request, (rank.get("trendanalysis") + "").replace(' ', '/')));
        
        Cell cell9 = row.createCell(9);
        cell9.setCellValue((String) rank.get("processresult"));
    }
    
    /**
     * @param request
     * @param list
     * @param workbook
     * @param sheet
     * @param hlinkStyle
     * @param i
     * @throws ParseException
     * @throws UnknownHostException
     * sfp业务处理表格单元格数据
     * 
     */
    private static void sfpCellAssignment(HttpServletRequest request, List<Map<String, Object>> list, Workbook workbook,
        Sheet sheet, HSSFCellStyle hlinkStyle, int i) throws ParseException, UnknownHostException
    {
        Map<String, Object> rank = list.get(i);
        HSSFRow row = (HSSFRow) sheet.createRow(i + 1);
        
        Cell cell0 = row.createCell(0);
        cell0.setCellValue(i + 1);
        
        Cell cell1 = row.createCell(1);
        cell1.setCellValue((String) rank.get("time"));
        
        Cell cell2 = row.createCell(2);
        cell2.setCellValue((String) rank.get("site"));
        
        Cell cell3 = row.createCell(3);
        cell3.setCellValue((String) rank.get("slot"));
        
        Cell cell4 = row.createCell(4);
        cell4.setCellValue((String) rank.get("rn"));
        
        Cell cell5 = row.createCell(5);
        cell5.setCellValue((String) rank.get("riskLevel"));
        
        Cell cell6 = row.createCell(6);
        cell6.setCellValue((String) rank.get("steady_mean"));
        
        Cell cell7 = row.createCell(7);
        cell7.setCellValue((String) rank.get("max_steady_diff"));
        
        Cell cell8 = row.createCell(8);
        cell8.setCellStyle(hlinkStyle);
        Hyperlink link1 = cell8.getHyperlink();
        if (null == link1)
        {
            CreationHelper creationHelper = workbook.getCreationHelper();
            link1 = creationHelper.createHyperlink(HyperlinkType.URL);
            creationHelper = null;
        }
        String linkStr = (rank.get("link") + "").replace(' ', '/');
        // 超链接的指向地址
        link1.setAddress(concatLink(TypeConstant.TYPE_SFP, request, linkStr));
        cell8.setHyperlink(link1);
        // cell上显示的值
        cell8.setCellValue(concatLink(TypeConstant.TYPE_SFP, request, linkStr));
        
        Cell cell9 = row.createCell(9);
        cell9.setCellValue((String) rank.get("processresult"));
    }
    
    private static void linkCellAssignment(HttpServletRequest request, List<Map<String, Object>> list,
        Workbook workbook, Sheet sheet, HSSFCellStyle hlinkStyle, int i) throws ParseException, UnknownHostException
    {
        Map<String, Object> rank = list.get(i);
        
        HSSFRow row = (HSSFRow) sheet.createRow(i + 1);
        
        Cell cell0 = row.createCell(0);
        cell0.setCellValue(i + 1);
        
        Cell cell1 = row.createCell(1);
        cell1.setCellValue((String) rank.get("time"));
        
        Cell cell2 = row.createCell(2);
        cell2.setCellValue((String) rank.get("trailname"));
        
        Cell cell3 = row.createCell(3);
        cell3.setCellValue((String) rank.get("startresourcename"));
        
        Cell cell4 = row.createCell(4);
        cell4.setCellValue((String) rank.get("endresourcename"));
        
        Cell cell5 = row.createCell(5);
        cell5.setCellValue((String) rank.get("risklevel"));
        
        Cell cell6 = row.createCell(6);
        cell6.setCellValue((String) rank.get("steadyvalue"));
        
        Cell cell7 = row.createCell(7);
        cell7.setCellValue((String) rank.get("maxdeviation"));
        
        Cell cell8 = row.createCell(8);
        cell8.setCellStyle(hlinkStyle);
        Hyperlink link1 = cell8.getHyperlink();
        if (null == link1)
        {
            CreationHelper creationHelper = workbook.getCreationHelper();
            link1 = creationHelper.createHyperlink(HyperlinkType.URL);
            creationHelper = null;
        }
        // 超链接的指向地址
        String linkStr = (rank.get("link") + "").replace(' ', '/');
        link1.setAddress(concatLink(TypeConstant.TYPE_LINK, request, linkStr));
        cell8.setHyperlink(link1);
        // cell上显示的值
        cell8.setCellValue(concatLink(TypeConstant.TYPE_LINK, request, linkStr));
        Cell cell9 = row.createCell(9);
        cell9.setCellValue((String) rank.get("processresult"));
    }
    
    private static void tunnelCellAssignment(HttpServletRequest request, List<Map<String, Object>> list,
        Workbook workbook, Sheet sheet, HSSFCellStyle hlinkStyle, int i) throws ParseException, UnknownHostException
    {
        Map<String, Object> rank = list.get(i);
        HSSFRow row = (HSSFRow) sheet.createRow(i + 1);
        
        Cell cell0 = row.createCell(0);
        cell0.setCellValue(i + 1);
        
        Cell cell1 = row.createCell(1);
        cell1.setCellValue((String) rank.get("time"));
        
        Cell cell2 = row.createCell(2);
        cell2.setCellValue((String) rank.get("trailname"));
        
        Cell cell3 = row.createCell(3);
        cell3.setCellValue((String) rank.get("startresourcename"));
        
        Cell cell4 = row.createCell(4);
        cell4.setCellValue((String) rank.get("endresourcename"));
        
        Cell cell5 = row.createCell(5);
        cell5.setCellValue((String) rank.get("risklevel"));
        
        Cell cell6 = row.createCell(6);
        cell6.setCellStyle(hlinkStyle);
        Hyperlink link1 = cell6.getHyperlink();
        if (null == link1)
        {
            CreationHelper creationHelper = workbook.getCreationHelper();
            link1 = creationHelper.createHyperlink(HyperlinkType.URL);
            creationHelper = null;
        }
        // 超链接的指向地址
        String linkStr = (rank.get("link") + "").replace(' ', '/');
        link1.setAddress(concatLink(TypeConstant.TYPE_TUNNEL, request, linkStr));
        cell6.setHyperlink(link1);
        // cell上显示的值
        cell6.setCellValue(concatLink(TypeConstant.TYPE_TUNNEL, request, linkStr));
        
        Cell cell7 = row.createCell(7);
        cell7.setCellValue((String) rank.get("processresult"));
    }
    
    private static void pwCellAssignment(HttpServletRequest request, List<Map<String, Object>> list, Workbook workbook,
        Sheet sheet, HSSFCellStyle hlinkStyle, int i) throws ParseException, UnknownHostException
    {
        Map<String, Object> rank = list.get(i);
        HSSFRow row = (HSSFRow) sheet.createRow(i + 1);
        
        Cell cell0 = row.createCell(0);
        cell0.setCellValue(i + 1);
        
        Cell cell1 = row.createCell(1);
        cell1.setCellValue((String) rank.get("time"));
        
        Cell cell2 = row.createCell(2);
        cell2.setCellValue((String) rank.get("trailname"));
        
        Cell cell3 = row.createCell(3);
        cell3.setCellValue((String) rank.get("startresourcename"));
        
        Cell cell4 = row.createCell(4);
        cell4.setCellValue((String) rank.get("endresourcename"));
        
        
        Cell cell5 = row.createCell(5);
        // 超链接的指向地址
        if (StringUtils.isEmpty(rank.get("PTNlink") + ""))
        {
            //为空不添加超链接
            cell5.setCellValue("");
        }else
        {
            Hyperlink link1 = cell5.getHyperlink();
            if (null == link1)
            {
                cell5.setCellStyle(hlinkStyle);
                CreationHelper creationHelper = workbook.getCreationHelper();
                link1 = creationHelper.createHyperlink(HyperlinkType.URL);
                creationHelper = null;
            }
            String linkStr = (rank.get("PTNlink") + "").replace(' ', '/');
            link1.setAddress(concatLink(TypeConstant.TYPE_LINK, request, linkStr));
            cell5.setHyperlink(link1);
            // cell上显示的值
            //cell5.setCellValue("PTNlink");
            cell5.setCellValue(concatLink(TypeConstant.TYPE_LINK, request, linkStr));
        }
        
        
        
        ArrayList<Map<String, String>> otnlinks =(ArrayList<Map<String, String>>)rank.get("OTNlink");
        if (CollectionUtils.isEmpty(otnlinks))
        {
            Cell cell6 = row.createCell(6);
            cell6.setCellValue("");
        }
        else{
            for (int j = 0; j < otnlinks.size(); j++)
            {
                Cell cell = row.createCell(6+j);
                cell.setCellStyle(hlinkStyle);
                Hyperlink link1 = cell.getHyperlink();
                if (null == link1)
                {
                    CreationHelper creationHelper = workbook.getCreationHelper();
                    link1 = creationHelper.createHyperlink(HyperlinkType.URL);
                    creationHelper = null;
                }
                // 超链接的指向地址
                String linkStr = (otnlinks.get(j).get("otnlink") + "").replace(' ', '/');
                link1.setAddress(concatLink(TypeConstant.TYPE_FEC, request, linkStr));
                cell.setHyperlink(link1);
                // cell上显示的值
                //cell.setCellValue("OTNlink"+j);
                cell.setCellValue(concatLink(TypeConstant.TYPE_FEC, request, linkStr));
            }
        }
    }
    
    /**
     * @param type
     * @param request
     * @param url
     * @return
     * @throws ParseException
     * @throws UnknownHostException
     * 获取风险定位页面链接
     */
    private static String concatLink(String type, HttpServletRequest request, String url)
        throws ParseException, UnknownHostException
    {
        String urlHeader = "";
        switch (type)
        {
            case "fec":
                urlHeader = "https://" + request.getServerName() + ":" + request.getServerPort()
                    + request.getContextPath() + baseUrl + "/p5_WDM_Name.jsp?";
                break;
            case "ots":
                urlHeader = "https://" + request.getServerName() + ":" + request.getServerPort()
                    + request.getContextPath() + baseUrl + "/p6_OTS_Name.jsp?";
                break;
            case "sfp":
                urlHeader = "https://" + request.getServerName() + ":" + request.getServerPort()
                    + request.getContextPath() + baseUrl + "/p7_SFP_Name.jsp?";
                break;
            case "link":
                urlHeader = "https://" + request.getServerName() + ":" + request.getServerPort()
                    + request.getContextPath() + baseUrl + "/ptn-fiber-location.jsp?";
                break;
            case "tunnel":
                urlHeader = "https://" + request.getServerName() + ":" + request.getServerPort()
                    + request.getContextPath() + baseUrl + "/ptn-tunnel-location.jsp?";
                break;
            default:
                break;
        }
        return urlHeader + url;
        
    }
    
    /**
     * @param type
     * @param request
     * @param url
     * @return
     * @throws ParseException
     * @throws UnknownHostException
     * 获取风险趋势页面链接
     */
    private static String concatLinkTrend(String type, HttpServletRequest request, String url)
        throws ParseException, UnknownHostException
    {
        String urlHeader = "";
        switch (type)
        {
            case "fec":
                urlHeader = "https://" + request.getServerName() + ":" + request.getServerPort()
                    + request.getContextPath() + baseUrl + "/fec_trend.jsp?";
                break;
            case "ots":
                urlHeader = "https://" + request.getServerName() + ":" + request.getServerPort()
                    + request.getContextPath() + baseUrl + "/ots_trend.jsp?";
                break;
            case "sfp":
                urlHeader = "https://" + request.getServerName() + ":" + request.getServerPort()
                    + request.getContextPath() + baseUrl + "/sfp_trend.jsp?";
                break;
            default:
                break;
        }
        return urlHeader + url;
    }
    
}
