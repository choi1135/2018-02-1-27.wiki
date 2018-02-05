/*
 * 文 件 名:  StringUtil.java
 * 版    权:  Huawei Technologies Co., Ltd. Copyright 2007-2013, All rights reserved
 * 描    述:  <描述>
 * 修 改 人:  l00221847 [李昀晟]
 * 修改时间:  2013-10-25
 */
package com.huawei.netcare.lite.common.util;

import java.io.File;
import java.io.IOException;
import java.util.ArrayList;
import java.util.Iterator;
import java.util.List;
import java.util.Map;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

import org.apache.commons.io.FileUtils;
import org.apache.commons.lang.StringUtils;

import net.sf.json.JSONArray;
import net.sf.json.JSONObject;

/**
 * 
 * <一句话功能简述>
 * <功能详细描述>
 * 
 * @author  
 * @version  [版本号, 2017年12月26日]
 * @see  [相关类/方法]
 * @since  [产品/模块版本]
 */
public final class StringUtil
{
    public static final String QUOTE_SINGLE = "'";
    
    public static final String QUOTE_DOUBLE = "\"";
    
    public static final String COMMA = ",";
    
    private static final String FILTER_TAB = "{\"4\":[\"&lt;\",\"&gt;\"],\"5\":[\"&amp;\"],\"6\":[\"&quot;\",\"&#x27;\",\"&#x2F;\"]}";
    
    public static String toString(Object obj)
    {
        if (null == obj)
            return "";
        else
            return obj.toString().trim();
    }
    
    /**
     *  <p>判断是否空字符串</p>
     *  
     *   <pre>del by Michael Jr. Chu z00201558
     *    	请使用 apache common包里的 StringUtils.isBlank(input, sep); 
     *    </pre>
     *   
     * @param input
     * @param separator
     * @return
     */
    public static Boolean isNullOrEmpty(String param)
    {
        if (null == param || param.trim().equals(""))
            return Boolean.valueOf(true);
        else
            return Boolean.valueOf(false);
    }
    
    /**
     * <p>去除字符串左右两端空格</p>
     * <pre>
     *      del by Michael Jr. Chu z00201558
     *    	请使用 apache common包里的 StringUtils.trim(input); 
     * </pre>
     * 
     * @param param
     * @return
     */
    public static String trim(String param)
    {
        if (null == param)
            return null;
        else
            return param.trim();
    }
    
    /**
     *  <p>分割字符串</p>
     *  
     *   <pre>del by Michael Jr. Chu
     *    	请使用 apache common包里的 StringUtils.split(input, sep); 
     *   </pre>
     *   
     * @param input
     * @param separator
     * @return
     */
    public static String[] split(String input, String separator)
    {
        if (isNullOrEmpty(input).booleanValue() || isNullOrEmpty(separator).booleanValue())
        {
            return null;
        }
        else
        {
            String regex = separator;
            regex = regex.replaceAll("(\\p{Punct})", "\\\\$1");
            return input.split(regex);
        }
    }
    
    /**
     * <p>Checks if a String is whitespace, empty ("") or null.</p>
     *
     * <pre>
     * StringUtils.isBlank(null)      = true
     * StringUtils.isBlank("")        = true
     * StringUtils.isBlank(" ")       = true
     * StringUtils.isBlank("bob")     = false
     * StringUtils.isBlank("  bob  ") = false
     * </pre>
     *
     * @param str  the String to check, may be null
     * @return <code>true</code> if the String is null, empty or whitespace
     * @since 2.0
     */
    public static boolean isBlank(String str)
    {
        int strLen;
        if (str == null || (strLen = str.length()) == 0)
        {
            return true;
        }
        for (int i = 0; i < strLen; i++)
        {
            if ((Character.isWhitespace(str.charAt(i)) == false))
            {
                return false;
            }
        }
        return true;
    }
    
    /**
     * <p>Checks if a String is not empty (""), not null and not whitespace only.</p>
     *
     * <pre>
     * StringUtils.isNotBlank(null)      = false
     * StringUtils.isNotBlank("")        = false
     * StringUtils.isNotBlank(" ")       = false
     * StringUtils.isNotBlank("bob")     = true
     * StringUtils.isNotBlank("  bob  ") = true
     * </pre>
     *
     * @param str  the String to check, may be null
     * @return <code>true</code> if the String is
     *  not empty and not null and not whitespace
     * @since 2.0
     */
    public static boolean isNotBlank(String str)
    {
        return !StringUtils.isBlank(str);
    }
    
    public static String format(String input, Map<String, String> params)
    {
        if (isNullOrEmpty(input).booleanValue())
        {
            return null;
        }
        if (null == params || params.size() == 0)
        {
            return input;
        }
        String tempStr = input;
        String reg = "#\\{(\\w+)\\}";
        Matcher match = Pattern.compile(reg).matcher(tempStr);
        do
        {
            if (!match.find())
            {
                break;
            }
            String propertyName = trim(match.group(1));
            String propertyValue = params.get(propertyName);
            if (!isNullOrEmpty(propertyValue).booleanValue())
            {
                tempStr = tempStr.replaceAll(
                    (new StringBuilder()).append("#\\{").append(propertyName).append("\\}").toString(), propertyValue);
            }
        } while (true);
        return tempStr;
    }
    
    public static boolean contains(String baseStr, String checkStr)
    {
        if (isNullOrEmpty(baseStr).booleanValue() || isNullOrEmpty(checkStr).booleanValue())
            return false;
        else
            return baseStr.indexOf(checkStr) != -1;
    }
    
    public static String merge(List<String> list, String separator)
    {
        if (list == null || list.size() == 0)
        {
            return null;
        }
        else
        {
            String array[] = new String[list.size()];
            list.toArray(array);
            return merge(array, separator);
        }
    }
    
    public static String merge(String array[], String separator)
    {
        if (array == null || array.length == 0)
            return null;
        if (separator == null)
            separator = "";
        StringBuilder sb = new StringBuilder();
        int count = array.length;
        for (int i = 0; i < count - 1; i++)
        {
            sb.append(array[i]);
            sb.append(separator);
        }
        
        sb.append(array[count - 1]);
        return sb.toString();
    }
    
    public static String singleQuote(String input)
    {
        if (null == input)
            input = "";
        return (new StringBuilder()).append("'").append(input).append("'").toString();
    }
    
    public static String doubleQuote(String input)
    {
        if (null == input)
            input = "";
        return (new StringBuilder()).append("\"").append(input).append("\"").toString();
    }
    
    public List<String> getListByComma(String filterStr)
    {
        List<String> list = new ArrayList<String>();
        //为空直接返回Empty
        if (isNullOrEmpty(filterStr))
        {
            return list;
        }
        
        //按照逗号分割
        String[] strs = filterStr.split(",");
        //如果分割的字符串数组不为空，开始组合。
        if (strs.length > 0)
        {
            for (String str : strs)
            {
                //排除掉为Empty的字符串
                if (!isNullOrEmpty(str))
                {
                    list.add(str);
                }
            }
        }
        
        return list;
    }
    
    /**
     * <check the s is number or not>
     * <非负整数>
     * @param s
     * @return
     * @see [类、类#方法、类#成员]
     */
    public static boolean isNumber(String s)
    {
        if (isNullOrEmpty(s))
        {
            return false;
        }

        String reg = "^\\d+$";
        Matcher match = Pattern.compile(reg).matcher(s);
        if (!match.find())
        {
            return false;
        }
        return true;
    }
    
    /**
     * <替换特殊字符>
     * < "<", ">" , "\"" , "'" , "/" , "&"  共6种特殊字符>
     * 
     * @param src
     * @return [参数说明]
     *
     * @author cWX467268
     * @dateTime 2017年11月30日 下午2:06:11
     */
    public static String encodeXSS(String src)
    {
        if (StringUtils.isBlank(src))
        {
            return "";
        }
        StringBuilder result = new StringBuilder();
        if (src != null)
        {
            for (int i = 0; i < src.length(); i++)
            {
                switch (src.charAt(i))
                {
                    case '<':
                        result.append("&lt;");
                        break;
                    case '>':
                        result.append("&gt;");
                        break;
                    case '"':
                        result.append("&quot;");
                        break;
                    case '\'':
                        result.append("&#x27;");
                        break;
                    case '/':
                        result.append("&#x2F;");
                        break;
                    case '&':
                        result.append("&amp;");
                        break;
                    default:
                        result.append(src.charAt(i));
                        break;
                }
            }
        }
        return result.toString();
    }
    
    /**
	 * Xss转义:[ '&lt;' , '&gt;' , '&#x2F;' , '&amp;' , '&#x27;' , '&quot;' ]<p>
	 * 跳过已转义的字符,对未转义的&进行转义
	 * @param src
	 * @return
	 */
	public static String encodeXssAll(String src) {
		if (StringUtils.isBlank(src)) {
			return "";
		}
		StringBuilder result = new StringBuilder();
		if (src != null) {
			for (int i = 0; i < src.length(); i++) {
				switch (src.charAt(i)) {
	                case '<':
	                    result.append("&lt;");
	                    break;
	                case '>':
	                    result.append("&gt;");
	                    break;
	                case '"':
	                    result.append("&quot;");
	                    break;
	                case '\'':
	                    result.append("&#x27;");
	                    break;
	                case '/':
	                    result.append("&#x2F;");
	                    break;
	                case '&':
	                	i = encodeAnd(src, result, i);
						break;
	                default:
	                    result.append(src.charAt(i));
	                    break;
				}
			}
		}
		return result.toString();
	}
    
	/**
	 * Xss转义:[ '&lt;' , '&gt;' , '&#x2F;' , '&amp;']<p>
	 * 跳过已转义的字符,对未转义的&进行转义
	 * @param src
	 * @return
	 */
	public static String encodeXssExclusive(String src) {
		if (StringUtils.isBlank(src)) {
			return "";
		}
		StringBuilder result = new StringBuilder();
		if (src != null) {
			src = src.trim();
			for (int i = 0; i < src.length(); i++) {
				switch (src.charAt(i)) {
					case '<':
						result.append("&lt;");
						break;
					case '>':
						result.append("&gt;");
						break;
					case '/':
						result.append("&#x2F;");
						break;
					case '&':
						i = encodeAnd(src, result, i);
						break;
					default:
						result.append(src.charAt(i));
						break;
				}
			}
		}
		return result.toString();
	}

	/**
	 * 跳过已转义的字符,对未转义的&进行转义
	 * 
	 * @param src
	 * @param result
	 * @param i
	 * @return
	 */
	@SuppressWarnings("unchecked")
	public static int encodeAnd(String src, StringBuilder result, int i) {
		JSONObject json = JSONObject.fromObject(FILTER_TAB);
		Iterator<String> keyIter = json.keys();
		boolean success = false;
		while (keyIter.hasNext()) {
			Object key = keyIter.next();
			int interval = Integer.parseInt((String) key);
			Iterator<String> valueIter = ((JSONArray) json.get(key)).iterator();
			while (valueIter.hasNext()) {
				String value = (String) valueIter.next();
				if (i <= src.length() - interval && value.equalsIgnoreCase(src.substring(i, i + interval))) {
					result.append(value);
					i += (interval - 1);
					success = true;
					break;
				}
			}
			if(success)
			{
				break;
			}
		}
		if (!success) {
			result.append("&amp;");
		}
		return i;
	}
    
    /**
     * <替换xss转义后的字符>
     * <功能详细描述>
     * @param str
     * @return [参数说明]
     *
     * @author p00288684
     * @dateTime 2017年12月5日 上午11:30:51
     */
    public static String replaceXSS(String str)
    {
        str = StringUtils.replace(str, " ", "+");
        str = StringUtils.replace(str, "&#x2F;", "/");
        str = StringUtils.replace(str, "&#x27;", "'");
        str = StringUtils.replace(str, "&quot;", "\"");
        str = StringUtils.replace(str, "&gt;", ">");
        str = StringUtils.replace(str, "&lt;", "<");
        str = StringUtils.replace(str, "&amp;", "&");
        return str;
    }
    
    /**
     * <还原转换后的编码>
     * <功能详细描述>
     * @param str
     * @return [参数说明]
     *
     * @author p00288684
     * @dateTime 2017年12月5日 下午5:45:38
     */
    public static String restoreXSS(String str)
    {
        str = StringUtils.replace(str, "&#x2F;", "/");
        str = StringUtils.replace(str, "&#x27;", "'");
        str = StringUtils.replace(str, "&quot;", "\"");
        str = StringUtils.replace(str, "&gt;", ">");
        str = StringUtils.replace(str, "&lt;", "<");
        str = StringUtils.replace(str, "&amp;", "&");
        return str;
    }
    

	/**
     * <还原转换后的反斜杠>
     * <功能详细描述>
     * @param str
     * @return [参数说明]
     *
     * @author p00288684
     * @dateTime 2017年12月5日 下午5:45:38
     */
    public static String restoreBackslash(String str)
    {
        return StringUtils.replace(str, "&#x2F;", "/");
    }


    /**
     * <路径标准化>
     * <功能详细描述>
     * @param path
     * @return [参数说明]
     *
     * @author lWX497082
     * @dateTime 2017年12月6日 下午8:44:48
     */
    public static String getStandardUrl(String path)
    {
        if(StringUtils.isBlank(path))
        {
            return StringUtils.EMPTY;
        }
      
        String canonicalPath = StringUtils.EMPTY;
        File file = FileUtils.getFile(path);   
        try
        {
            canonicalPath = file.getCanonicalPath();           
        }
        catch (IOException e)
        {
            return path;
        }
        return canonicalPath;
    }
}