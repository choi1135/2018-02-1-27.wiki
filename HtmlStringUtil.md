package com.huawei.netcare.lite.common.util;

import java.text.SimpleDateFormat;
import java.util.Date;
import org.apache.commons.lang.StringUtils;

/**
 * Html特殊字符转义
 * 
 
 */
public class HtmlStringUtil
{
    /**
    * HTML关键字处理<p>
    * 将空格，“&，<,>,\"转义
    * 
    * @param txt
    * @return String
    */
    public static String textToHtmlNoBR(String txt)
    {
        
        String result = txt;
        if (result == null)
        {
            return result;
        }
        result = replaceAll(result, "&", "&amp;");
        result = replaceAll(result, "<", "&lt;");
        result = replaceAll(result, ">", "&gt;");
        result = replaceAll(result, "\"", "&quot;");
        return result;
    }
    
    /**
     * <HTML关键字处理><p>
     * 将空格，换行，“&，<,>,\"转义
     * 
     * @param txt
     * @return String
     */
    public static String textToHtmlEx(String txt)
    {
        
        String result = txt;
        if (result == null)
        {
            return result;
        }
        result = replaceAll(result, "&", "&amp;");
        result = replaceAll(result, "<", "&lt;");
        result = replaceAll(result, ">", "&gt;");
        result = replaceAll(result, "\"", "&quot;");
        result = replaceAll(result, "\r\n", "<br>");
        result = replaceAll(result, "\r", "<br>");
        result = replaceAll(result, "\n", "<br>");
        return result;
    }
    
    /**
     * <HTML关键字至文本反处理>
     * 
     * @param str
     * @return String
     */
    public static String textToHtml(String str)
    {
        
        String result = str;
        if (result == null)
        {
            return result;
        }
        result = replaceAll(result, "&", "&amp;");
        result = replaceAll(result, "<", "&lt;");
        result = replaceAll(result, ">", "&gt;");
        result = replaceAll(result, "\"", "&quot;");
        result = replaceAll(result, "\r\n", "<br>");
        result = replaceAll(result, "\r", "<br>");
        result = replaceAll(result, "\n", "<br>");
        return result;
    }
    
    /**
     * 将'<' 转换成&lt这种形式
     * 
     * @param str
     * @return String
     */
    public static String textToHtmlNoBr(String str)
    {
        String result = str;
        if (result == null)
        {
            return result;
        }
        result = replaceAll(result, "&", "&amp;");
        result = replaceAll(result, "<", "&lt;");
        result = replaceAll(result, ">", "&gt;");
        return result;
    }
    
    /**
     * <字符串大量替换><br/>
     * 将str字符串中的replacing字符替换成replacement字符
     * 
     * @param src [替换字符源]
     * @param replacing  [替换目标字符]
     * @param replacement [替换结果字符]
     * 
     * @return String [替换结果]
     */
    public static String replaceAll(String src, String replacing,
            String replacement)
    {
        String result = null;
        StringBuilder builder = new StringBuilder(src);
        int searchIndex = 0;
        int replacingLength = replacing.length();
        int replacementLength = replacement.length();
        while (true)
        {
            int index = builder.indexOf(replacing, searchIndex);
            if (index == -1)
            {
                break;
            }
            builder.delete(index, index + replacingLength);
            builder.insert(index, replacement);
            searchIndex = index + replacementLength;
        }
        result = builder.toString();
        return result;
    }
    
    /**
     * <判断日期是否为空，格式化日期>
     * 
     * @param str
     * @return String
     */
    public static String delNull(Date date)
    {
        String returnStr = "";
        if (date != null)
        {
            SimpleDateFormat sf = new SimpleDateFormat("yyyy年MM月dd日 HH:mm:ss ");
            returnStr = sf.format(date);
        }
        return returnStr;
    }
    
    /**
     * <判断字符串是否为空>
     * 
     * @param str
     * @return String
     */
    public static String delNull(String str)
    {
        String returnStr = "";
        if (StringUtils.isNotBlank(str))
        {
            returnStr = str;
        }
        return returnStr;
    }
    
    /**
     * <换行统一处理>
     * <功能详细描述>
     * @param str
     * @return String
     */
    public static String replaceDosLine(String str)
    {
        String result = replaceAll(str, "\r\n", "\n");
        result = replaceAll(result, "\n", "\r\n");
        return result;
        
    }
    
    /**
     * <sql特殊字符处理>
     * <功能详细描述>
     * @param str
     *
     * @return String
     */
    public static String replaceSql(String str)
    {
        String result = replaceAll(str, "%", "%25");
        result = replaceAll(result, "&", "%26");
        result = replaceAll(result, "\\", "%5c");
        result = replaceAll(result, "_", "%5f");
        return result;
        
    }
}
