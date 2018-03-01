/*
 * 文件名：DataTimeUtil.java
 * 版权：Copyright 2006-2007 Huawei Tech. Co. Ltd. All Rights Reserved. 
 * 描述�?DataTimeUtil.java
 * 修改人：x65556
 * 修改时间：Jan 8, 2008
 * 修改内容：新�?
 */
package com.huawei.netcare.lite.common.util;

import java.sql.Timestamp;
import java.text.DateFormat;
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.Calendar;
import java.util.Date;

import org.apache.commons.lang.time.FastDateFormat;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import com.huawei.netcare.lib.util.CodeCCUtils;

/**
 * 
 * 日期时间工具�?
 * 
 
 */
public class DateTimeUtils
{

    private static final FastDateFormat YYYYMMDDHHMMSS_FORMAT = FastDateFormat
            .getInstance("yyyy-MM-dd HH:mm:ss");

    private static final FastDateFormat YYYY_MM_DD = FastDateFormat
            .getInstance("yyyy-MM-dd");

    private static final FastDateFormat YYYYMMDD = FastDateFormat
            .getInstance("yyyyMMdd");

    private static final FastDateFormat YYYYMMDDHHMMSS_FORMAT1 = FastDateFormat
            .getInstance("yyyyMMddHHmmss");
    private static final Logger Logger = LoggerFactory.getLogger(DateTimeUtils.class);


    /**
     * 
     * 将日期格式化为YYYYMMDDHHMMSS�?
     * 
     * @param date
     *            带格式化日期，如果日期为空则放回为当前日�?
     * @return
     */
    public static String convertDataTostr(Date date)
    {
        if (date == null)
        {
            date = new Date();
        }

        return YYYYMMDDHHMMSS_FORMAT1.format(date);
    }

    /**
     * 将yyyy-MM-dd字符串转化为日期对象
     * 
     * @param str
     *            要转换的时间字符�?
     * @return Date对象
     * @throws ParseException
     *             转换异常
     */
    public static Date convertDateStringToDate(String str)
            throws ParseException
    {
        if (isNullString(str))
        {
            return new Date();
        }

        DateFormat dateFormat = new SimpleDateFormat("yyyy-MM-dd");

        Date date = dateFormat.parse(str);
        return date;
    }

    /**
     * 将long转为字符�?�?179759514447转为
     * 
     * @param str
     *            要转换的时间字符�?
     * @return Date对象
     * @throws ParseException
     */
    public static String convertLongToString(long time)
    {
        Date date = new Date(time);
        return convertDateTimeToString(date);
    }

    /**
     * 将yyyy-MM-dd HH:mm:ss字符串转化为日期对象
     * 
     * @param str
     *            要转换的时间字符�?
     * @return Date对象
     * @throws ParseException
     */
    public static Date convertStringToDateTime(String str)
            throws ParseException
    {
        if (isNullString(str))
        {
            return null;
        }

        SimpleDateFormat dateTimeFormat = new SimpleDateFormat(
                "yyyy-MM-dd HH:mm:ss");

        Date date = dateTimeFormat.parse(str);
        return date;
    }

    /**
     * 将字符串转换为yyyy-MM-dd hh24:mi:ss
     * 
     * @param date
     *            要转换的时间对象
     * @return String字符�?
     */
    public static String convertDateTimeToString(Date date)
    {
        if (date == null)
        {
            return null;
        }

        String yearSecond = YYYYMMDDHHMMSS_FORMAT.format(date);

        return yearSecond;
    }

    /**
     * 将年月日 日期类型转为字符�?
     * 
     * @param date
     *            要转换的时间对象
     * @return String字符�?yyyy-MM-dd>
     */
    public static String convertDateToString(Date date)
    {
        if (date == null)
        {
            return null;
        }

        String dateStr = YYYY_MM_DD.format(date);

        return dateStr;
    }

    /**
     * Calendar类型转为年月日时分秒字符�?
     * 
     * @param calendar
     *            要转换的时间对象
     * @return String字符�?
     */
    public static String convertCalendarToDateTimeString(Calendar calendar)
    {
        if (calendar == null)
        {
            return null;
        }

        Date date = calendar.getTime();

        String yearSecond = YYYYMMDDHHMMSS_FORMAT.format(date);

        return yearSecond;
    }

    /**
     * Calendar类型转为年月日字符串
     * 
     * @param calendar
     *            要转换的时间对象
     * @return String字符�?yyyy-MM-dd>
     */
    public static String convertCalendarToDateString(Calendar calendar)
    {

        if (calendar == null)
        {
            return null;
        }

        Date date = calendar.getTime();

        String yearSecond = YYYY_MM_DD.format(date);

        return yearSecond;
    }

    /**
     * 得到当前时间YYYYMMDDHHMMSS
     * 
     * @return YYYYMMDDHHMMSS
     */
    public static String getCurrentDateTimeString()
    {
        Calendar calendar = Calendar.getInstance();

        Date date = calendar.getTime();

        String yearSecond = YYYYMMDDHHMMSS_FORMAT.format(date).replaceAll("-",
                "").replaceAll(" ", "").replaceAll(":", "");

        return yearSecond;
    }

    /**
     * 得到当前时间YYYY-MM-DD HH:MM:SS
     * 
     * @return YYYY-MM-DD HH:MM:SS
     */
    public static String getCurrentDateTimeString2()
    {
        Calendar calendar = Calendar.getInstance();

        Date date = calendar.getTime();

        String yearSecond = YYYYMMDDHHMMSS_FORMAT.format(date);

        return yearSecond;
    }

    /**
     * 将年月日，时分秒字符串转为Calendar对象
     * 
     * @param strDate
     *            yyyy-MM-dd HH:mm:ss
     * @return Calendar
     */
    public static Calendar convertDateTimeStringToCalendar(String strDate)

    {
        if (isNullString(strDate))
        {
            return null;
        }
        Date date = null;
        try
        {
            date = convertStringToDateTime(strDate);
        }
        catch (ParseException e)
        {

            CodeCCUtils.errorLog(Logger, "convertDateTimeStringToCalendar Exception", e);
        }

        Calendar calender = Calendar.getInstance();

        if (date != null)
        {
            calender.setTime(date);
            return calender;
        }
        else
        {
            return null;
        }

    }

    /**
     * 将年-�?�?字符串转为Calendar对象
     * 
     * @param strDate
     *            yyyy-MM-dd
     * @return Calendar
     */
    public static Calendar convertDateStringToCalendar(String strDate)
            throws ParseException
    {
        if (isNullString(strDate))
        {
            return null;
        }
        Date date = convertDateStringToDate(strDate);

        Calendar calender = Calendar.getInstance();

        calender.setTime(date);

        return calender;

    }

    /**
     * 将时:�?秒转化为Calendar对象
     * 
     * @param strTime
     *            HH:mm:ss
     * @return Calendar
     */
    public static Calendar convertTimeStringToCalendar(String strTime)
    {
        if (isNullString(strTime))
        {
            return null;
        }
        Calendar calender = Calendar.getInstance();

        String[] times = strTime.split(":");

        int times_length = times.length;

        calender.set(Calendar.HOUR_OF_DAY, Integer.parseInt(times[0]));
        if (times_length > 1)
        {
            calender.set(Calendar.MINUTE, Integer.parseInt(times[1]));
        }
        else
        {
            calender.set(Calendar.MINUTE, 0);
        }
        if (times_length > 2)
        {
            calender.set(Calendar.SECOND, Integer.parseInt(times[2]));
        }
        else
        {
            calender.set(Calendar.SECOND, 0);
        }

        return calender;

    }

    /**
     * 对年-�?日转为java.sql.Date对象
     * 
     * @param strDate
     *            yyyy-MM-dd
     * @return java.sql.Date
     * @throws ParseException
     */
    public static java.sql.Date convertStringToSQLDate(String strDate)
            throws ParseException
    {
        if (isNullString(strDate))
        {
            return null;
        }
        Date date = convertDateStringToDate(strDate);

        java.sql.Date sqlDate = new java.sql.Date(date.getTime());

        return sqlDate;

    }

    /**
     * 获取当前时间的年月日对应的java.sql.Date对象
     * 
     * @return java.sql.Date
     * @throws ParseException
     */
    public static java.sql.Date getCurrentSQLDate()
    {
        Date date = new Date();
        java.sql.Date sqlDate = new java.sql.Date(date.getTime());
        return sqlDate;
    }

    /**
     * 
     * 获取当前时间java.sql.Timestamp�?
     * 
     * @return
     */
    public static Timestamp getCurrentTimestamp()
    {
        Date currDate = new Date();
        return new Timestamp(currDate.getTime());
    }

    /**
     * 
     * 格式化日期为yyyyMMdd格式�?
     * 
     * @param date
     * @return <yyyyMMdd>
     */
    public static String formatDateToYYYYMMDDstr(Date date)
    {
        if (null == date)
        {
            date = new Date();
        }
        return YYYYMMDD.format(date);
    }

    /**
     * 
     * 字符串转换为yyyyMMdd日期类型�?
     * 
     * @param str
     * @return
     */
    public static Date parseYYYYMMDDstrToDate(String str)
    {
        try
        {
            if (isNullString(str))
            {
                return null;
            }
            SimpleDateFormat dateTimeFormat = new SimpleDateFormat("yyyyMMdd");
            Date date = dateTimeFormat.parse(str);
            return date;
        }
        catch (Exception e)
        {

            CodeCCUtils.errorLog(Logger, "Exception", e);
        }
        return null;
    }

    /**
     * 验证字符串是否为�?
     * 
     * @param string
     *            待验证的字符�?
     * @return boolean
     */
    public static boolean isNullString(String string)
    {
        if (string == null || string.length() == 0)
        {
            return true;
        }
        return false;
    }
	/**
	 * @param date
	 * @param minute
	 * @return
	 */
	public static Date addMinute(Date date, int minute) {
		Calendar c1 = Calendar.getInstance();
		c1.setTime(date);
		c1.add(Calendar.MINUTE, minute);
		return c1.getTime();
	}
	/**
	 * @param date
	 * @param day
	 * @return
	 */
	public static Date addDay(Date date, int day) {
		Calendar c1 = Calendar.getInstance();
		c1.setTime(date);
		c1.add(Calendar.DATE, day);
		return c1.getTime();
	}
//	public static Date addMilliSeconds(Date date, int millisecond) {
//		Calendar c1 = Calendar.getInstance();
//		c1.setTime(date);
//		c1.add(Calendar.MILLISECOND, millisecond);
//		return c1.getTime();
//	}
	
	/*
     * 获取当前时间的前7天日期
     */
    public static String getPastDate(FastDateFormat min_time, int window_len)
    {
        Calendar calendar = Calendar.getInstance();
        calendar.set(Calendar.DAY_OF_YEAR, calendar.get(Calendar.DAY_OF_YEAR) - window_len);
        Date today = calendar.getTime();
        SimpleDateFormat format = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
        String result = format.format(today);
        return result;
        
    }
    
    /**
     * 获取输入日期的前N天日期
     * 
     * @param str
     *            输入的日期
     * @param day_or_hour
     * @param window_len
     *            前几天
     * @return
     * @throws ParseException
     */
    public static String getDateReferInput(String str, String day_or_hour, int window_len) throws ParseException
    {
        SimpleDateFormat format = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
        Date date = format.parse(str);
        
        Calendar calendar = Calendar.getInstance();
        calendar.setTime(date);
        if (day_or_hour.equals("d"))
        {
            calendar.set(Calendar.DAY_OF_YEAR, calendar.get(Calendar.DAY_OF_YEAR) - window_len);
        }
        else if (day_or_hour.equals("h"))
        {
            calendar.set(Calendar.HOUR_OF_DAY, calendar.get(Calendar.HOUR_OF_DAY) - window_len);
        }
        else if (day_or_hour.equals("m"))
        {
            calendar.set(Calendar.MINUTE, calendar.get(Calendar.MINUTE) - window_len);
        }
        else if (day_or_hour.equals("s"))
        {
            calendar.set(Calendar.SECOND, calendar.get(Calendar.SECOND) - window_len);
        }
        else
        {
            return "error setting the window length unit";
        }
        Date time = calendar.getTime();
        String result = format.format(time);
        
        return result;
        
    }
}
