package com.huawei.netcare.lite.common.util;

import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

import org.apache.commons.lang.StringUtils;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import com.huawei.netcare.lib.util.CodeCCUtils;
import com.huawei.netcare.lib.util.SecurityString;
import com.huawei.netcare.pub.constant.PubConstants;

/**
 * 
 * <一句话功能简述>
 * <功能详细描述>
 * 

 */
public abstract class DateCheckUtil
{
    
    private static final Logger LOG = LoggerFactory.getLogger(DateCheckUtil.class);
    
    /**
     * 检查日期格式是否正确。
     * YYYY-MM-DD，闰年有02月29日，平年没有2月29日。
     * ------------------------------
     * 合法日期范围：
     * DateTime值类型表示值范围在公元（基督纪元）0001 年 1 月 1 日午夜 12:00:00 到公元 (C.E.) 9999 年 12 月 31 日晚上 11:59:59 之间的日期和时间。
     * ------------------------------
     * 什么是闰年？
     * 关于公历闰年是这样规定的：地球绕太阳公转一周叫做一回归年，一回归年长365日5时48分 46秒。
     * 因此，公历规定有平年和闰年，平年一年有365日，比回归年短0.2422日，四年共短0.9688日，故每四年增加一日，这一年有366日，就是闰年。
     * 但四年增加一日比四个回归年又多0.0312日,400年后将多3.12日,故在400年中少设3个闰年,也就是在400年中只设97个闰年，这样公历年的平均长度与回归年就相近似了。
     * 由此规定：年份是整百数的必须是400的倍数才是闰年，例如1900年、2100年就不是闰年。
     * ------------------------------
     * 
     * @param dateStr 日期字符串.
     * @return boolean true:格式正确；false：格式错误。
     * 
     * @author  h00100644 [何保健]
     * @since  2013-3-25 下午02:47:04
     */
    public static boolean checkDate(String dateStr)
    {
        return checkPattern(dateStr, PubConstants.PATTERN_DATE);
    }
    
    /**
     * 检查时间格式
     * 分钟只能是00、15、30、45这4个时间.
     * 
     * @param timeStr 时间字符串.
     * @return boolean true:格式正确；false：格式错误。
     * 
     * @author  h00100644 [何保健]
     * @since  2013-3-25 下午03:25:30
     */
    public static boolean checkTime15(String timeStr)
    {
        return checkPattern(timeStr, PubConstants.PATTERN_TIME_15);
    }
    
    /**
     * 检查时间格式HH24:MI
     * 
     * @param timeStr 时间字符串，如“08:05”.
     * @return boolean true:格式正确；false：格式错误。
     * 
     * @author  h00100644 [何保健]
     * @since  2013-3-25 下午03:25:30
     */
    public static boolean checkTime(String timeStr)
    {
        return checkPattern(timeStr, PubConstants.PATTERN_TIME);
    }
    
    /**
     * 按给定的正则表达式检查输入的字符串格式是否合法.
     * 
     * @param srcStr 输入字符串.
     * @param patternStr 输入字符串的正则表达式.
     * @return boolean true:格式正确；false：格式错误。
     * 
     * @author  h00100644 [何保健]
     * @since  2013-3-25 下午03:25:30
     */
    public static boolean checkPattern(String srcStr, String patternStr)
    {
        if (srcStr == null)
        {
            return false;
        }
        Pattern p = Pattern.compile(patternStr);
        Matcher m = p.matcher(srcStr);
        return m.matches();
    }
    
    public static String format(final Date date, final String format)
    {
        return new SimpleDateFormat(format).format(date);
    }
    
    /**
     * <对时间参数进行合法校验,是否为"yyyy-MM-dd HH:mm:ss"格式>
     * 
     * @param date  "需要校验的日期"
     * @param dateFormat    "yyyy-MM-dd HH:mm:ss"
     * @return [验证失败返回"",验证成功返回自身]
     *
     * @author cWX467268
     * @dateTime 2017年11月3日 上午10:48:11
     */
    public static String checkDateTimeFormat(String date, String dateFormat)
    {
        if (!StringUtils.equals(StringUtils.trim(dateFormat), "yyyy-MM-dd HH:mm:ss"))
        {
            CodeCCUtils.infoLog(LOG, "the dateFormat is not 'yyyy-MM-dd HH:mm:ss', illegal param!");
            return "";
        }
        String timeFormat = StringUtils.trim(date);
        if (StringUtils.isBlank(timeFormat))
        {
            CodeCCUtils.infoLog(LOG, "the date is blank.");
            return "";
        }
        if (StringUtils.length(timeFormat) != 19)
        {
            CodeCCUtils.infoLog(LOG, "the date's format don't match 'yyyy-MM-dd HH:mm:ss', illegal param!");
            return "";
        }
        String filterToString = SecurityString.filterToString(timeFormat);
        if (StringUtils.isBlank(filterToString))
        {
            CodeCCUtils.infoLog(LOG, "SecurityString filterToString the date is blank, illegal param!");
            return "";
        }
        try
        {
            SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
            sdf.setLenient(false);
            Date dff = sdf.parse(filterToString);
            if (dff == null)
            {
                CodeCCUtils.infoLog(LOG, "the result of the date parsed is null, illegal param!");
                return "";
            }
        }
        catch (ParseException e)
        {
            CodeCCUtils.errorLog(LOG, "the date parse Exception, illegal param!");
            return "";
        }
        return filterToString;
    }
    
    /**
     * <对时间参数进行合法校验,是否为"yyyy-MM-dd"格式>
     * 
     * @param date  "需要校验的日期"
     * @param dateFormat    "yyyy-MM-dd"
     * @return [验证失败返回"",验证成功返回自身]
     *
     * @author cWX467268
     * @dateTime 2017年11月3日 上午10:50:49
     */
    public static String checkDateFormat(String date, String dateFormat)
    {
        if (!StringUtils.equals(StringUtils.trim(dateFormat), "yyyy-MM-dd"))
        {
            CodeCCUtils.infoLog(LOG, "the dateFormat is not 'yyyy-MM-dd', illegal param!");
            return "";
        }
        
        String timeFormat = StringUtils.trim(date);
        if (StringUtils.isBlank(timeFormat))
        {
            CodeCCUtils.infoLog(LOG, "the date is blank.");
            return "";
        }
        if (StringUtils.length(timeFormat) != 10)
        {
            CodeCCUtils.infoLog(LOG, "the date's format don't match 'yyyy-MM-dd', illegal param!");
            return "";
        }
        
        String filterToString = SecurityString.filterToString(timeFormat);
        if (StringUtils.isBlank(filterToString))
        {
            CodeCCUtils.infoLog(LOG, "SecurityString filterToString the date is blank, illegal param!");
            return "";
        }
        try
        {
            SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
            sdf.setLenient(false);
            Date dff = sdf.parse(filterToString);
            if (dff == null)
            {
                CodeCCUtils.infoLog(LOG, "the result of the date parsed is null, illegal param!");
                return "";
            }
        }
        catch (ParseException e)
        {
            CodeCCUtils.errorLog(LOG, "the date parse Exception, illegal param!");
            return "";
        }
        return filterToString;
    }
    
    /**
     * @param String
     * @param timeStamp
     * @return currentTimeMillis or timeStamp
     */
    public static String checkTimeStamp(String timeStamp)
    {
        //判断时间戳是否为空，如果是则返回null
        if (timeStamp == null || timeStamp.length() == 0)
        {
            return null;
        }
        else
        {
            //如果时间戳长度不是13位，则返回null
            if (timeStamp.length() != PubConstants.lengthOfTimeStamp)
            {
                return null;
            }
            else
            {
                Pattern pattern = Pattern.compile(PubConstants.NUM_REGREX);//判断时间戳是否为数字
                Matcher matcher = pattern.matcher((CharSequence)timeStamp);
                if (matcher.matches())
                {
                    return timeStamp;
                }
                else
                {
                    return null;
                }
            }
        }
    }
}
