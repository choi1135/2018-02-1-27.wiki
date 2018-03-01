package com.huawei.netcare.lite.common.util;

import java.text.DateFormat;
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.ArrayList;
import java.util.Calendar;
import java.util.Date;
import java.util.GregorianCalendar;
import java.util.HashMap;
import java.util.List;
import java.util.Locale;
import java.util.Map;
import java.util.TimeZone;

/**
 * 
 * <一句话功能简述>
 * <功能详细描述>

 */
public class DateUtils
{
	/**
     * Date format exception. Thrown when date format is illegal.
     * 
     * @author h00180122
     * @since EnterpriseSupport V100R001C00, Dec 29, 2011
     */
    public static class DateFormatException extends RuntimeException
    {
        /**
         * serialVersionUID.
         */
        private static final long serialVersionUID = 1L;
        
        /**
         * Default constructor.
         */
        public DateFormatException()
        {
        }
        
        /**
         * Constructor.
         * 
         * @param message
         *            exception message
         * @param cause
         *            exception cause
         */
        public DateFormatException(final String message, final Throwable cause)
        {
            super(message, cause);
        }
        
        /**
         * Constructor.
         * 
         * @param message
         *            exception message
         */
        public DateFormatException(final String message)
        {
            super(message);
        }
        
        /**
         * Constructor.
         * 
         * @param cause
         *            exception cause
         */
        public DateFormatException(final Throwable cause)
        {
            super(cause);
        }
        
    }
    
    /**
     * Number of milliseconds in a standard second.
     */
    public static final long MILLIS_PER_SECOND = 1000;
    
    /**
     * Number of milliseconds in a standard minute.
     */
    public static final long MILLIS_PER_MINUTE = 60L * 1000;
    
    /**
     * Number of milliseconds in a standard hour.
     */
    public static final long MILLIS_PER_HOUR = 60L * 60 * 1000;
    
    /**
     * Number of milliseconds in a standard day.
     */
    public static final long MILLIS_PER_DAY = 24L * 60 * 60 * 1000;
    
    /**
     * Number of days in a standard week.
     */
    public static final int DAYS_PER_WEEK = 7;
    
    /**
     * Default date pattern. (without time).
     */
    public static final String DEFAULT_DATE_FORMAT = "yyyy-MM-dd";
    
    /**
     * Default date time pattern.
     */
    public static final String DEFAULT_DATE_TIME_FORMAT = "yyyy-MM-dd HH:mm:ss";
    
    /**
     * Default date time pattern.
     */
    public static final String DEFAULT_HH_MM_FORMAT = "HH:mm";
    
    /**
     * Default date time pattern.
     */
    public static final String DEFAULT_DATE_TIME_SEARCH_FORMAT = "HH:mm:ss dd/MM/yyyy";
    
    /**
     * Full date time pattern.
     */
    public static final String FULL_DATE_TIME_FORMAT = "yyyy-MM-dd HH:mm:ss.SSS";
    
    /**
     * GMT time pattern.
     */
    public static final String GMT_FORMAT = "EEE, dd MMM yyyy HH:mm:ss z";
    
    /**
      * Default date time pattern.
      */
    public static final String DEFAULT_DATE_TIME_MIN_FORMAT = "yyyy-MM-dd HH:mm";
    
    /**
     * 默认中文格式时间
     */
    public static final String DEFAULT_ZH_DATE_TIME_MIN_FORMAT = "yyyy年MM月dd日 HH:mm";
    
    /**
     * Default constructor.
     */
    private DateUtils()
    {
    }
    
    
    /**
     * @return
     */
    public static Map<String, String> getCurrentYearAndMonth()
    {
        SimpleDateFormat df = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
        String date = df.format(new Date()).toString();
        Map<String, String> map = new HashMap<String, String>();
        String year = date.split("-")[0];
        String month = date.split("-")[1];
        map.put("year", year);
        map.put("month", month);
        return map;
    }
    
    
    /**
     * Adds a number of years to a date returning a new object. The original
     * date object is unchanged.
     * 
     * @param date
     *            the date, not null
     * @param amount
     *            the amount to add, may be negative
     * @return the new date object with the amount added
     */
    public static Date addYears(final Date date, final int amount)
    {
        return addInternal(date, Calendar.YEAR, amount);
    }
    
    /**
     * Adds a number of months to a date returning a new object. The original
     * date object is unchanged.
     * 
     * @param date
     *            the date, not null
     * @param amount
     *            the amount to add, may be negative
     * @return the new date object with the amount added
     */
    public static Date addMonths(final Date date, final int amount)
    {
        return addInternal(date, Calendar.MONTH, amount);
    }
    
    /**
     * Adds a number of weeks to a date returning a new object. The original
     * date object is unchanged.
     * 
     * @param date
     *            the date, not null
     * @param amount
     *            the amount to add, may be negative
     * @return the new date object with the amount added
     */
    public static Date addWeeks(final Date date, final int amount)
    {
        return addDays(date, DAYS_PER_WEEK * amount);
    }
    
    /**
     * Adds a number of days to a date returning a new object. The original date
     * object is unchanged.
     * 
     * @param date
     *            the date, not null
     * @param amount
     *            the amount to add, may be negative
     * @return the new date object with the amount added
     */
    public static Date addDays(final Date date, final int amount)
    {
        if (date == null)
        {
            throw new IllegalArgumentException("date should not be null!");
        }
        return new Date(date.getTime() + MILLIS_PER_DAY * amount);
    }
    
    /**
     * Adds a number of hours to a date returning a new object. The original
     * date object is unchanged.
     * 
     * @param date
     *            the date, not null
     * @param amount
     *            the amount to add, may be negative
     * @return the new date object with the amount added
     */
    public static Date addHours(final Date date, final int amount)
    {
        if (date == null)
        {
            throw new IllegalArgumentException("date should not be null!");
        }
        return new Date(date.getTime() + MILLIS_PER_HOUR * amount);
    }
    
    /**
     * Adds a number of milliseconds to a date returning a new object. The
     * original date object is unchanged.
     * 
     * @param date
     *            the date, not null
     * @param amount
     *            the amount to add, may be negative
     * @return the new date object with the amount added
     */
    public static Date addMilliseconds(final Date date, final int amount)
    {
        if (date == null)
        {
            throw new IllegalArgumentException("date should not be null!");
        }
        return new Date(date.getTime() + amount);
    }
    
    /**
     * Adds a number of minutes to a date returning a new object. The original
     * date object is unchanged.
     * 
     * @param date
     *            the date, not null
     * @param amount
     *            the amount to add, may be negative
     * @return the new date object with the amount added
     */
    public static Date addMinutes(final Date date, final int amount)
    {
        if (date == null)
        {
            throw new IllegalArgumentException("date should not be null!");
        }
        return new Date(date.getTime() + MILLIS_PER_MINUTE * amount);
    }
    
   
    /**
     * Adds a number of seconds to a date returning a new object. The original
     * date object is unchanged.
     * 
     * @param date
     *            the date, not null
     * @param amount
     *            the amount to add, may be negative
     * @return the new date object with the amount added
     */
    public static Date addSeconds(final Date date, final int amount)
    {
        return new Date(date.getTime() + MILLIS_PER_SECOND * amount);
    }
   
    /**
     * Internal add method.
     * 
     * @param date
     *            the original date
     * @param calendarField
     *            the calendar field
     * @param amount
     *            the amount to add
     * @return the new date object with the amount added
     */
    private static Date addInternal(final Date date, final int calendarField,
            final int amount)
    {
        if (date == null)
        {
            throw new IllegalArgumentException("date should not be null!");
        }
        Calendar calendar = new GregorianCalendar();
        calendar.setTime(date);
        calendar.add(calendarField, amount);
        return calendar.getTime();
    }
    
    /**
     * Internal set method.
     * 
     * @param date
     *            the original date
     * @param calendarField
     *            the calendar field
     * @param value
     *            the amount to set
     * @return the new date object with the amount set
     */
    private static Date setInternal(final Date date, final int calendarField,
            final int value)
    {
        if (date == null)
        {
            throw new IllegalArgumentException("date should not be null!");
        }
        Calendar calendar = new GregorianCalendar();
        calendar.setTime(date);
        calendar.set(calendarField, value);
        return calendar.getTime();
    }
    
    /**
     * Sets the day of month field to a date returning a new object. The
     * original date object is unchanged.
     * 
     * @param date
     *            the date, not null
     * @param value
     *            the value to set
     * @return a new Date object set with the specified value
     */
    public static Date setDay(final Date date, final int value)
    {
        return setInternal(date, Calendar.DAY_OF_MONTH, value);
    }
    
    /**
     * Sets the hour field to a date returning a new object. The original date
     * object is unchanged.
     * 
     * @param date
     *            the date, not null
     * @param value
     *            the value to set
     * @return a new Date object set with the specified value
     */
    public static Date setHour(final Date date, final int value)
    {
        return setInternal(date, Calendar.HOUR, value);
    }
    
    /**
     * Sets the minute field to a date returning a new object. The original date
     * object is unchanged.
     * 
     * @param date
     *            the date, not null
     * @param value
     *            the value to set
     * @return a new Date object set with the specified value
     */
    public static Date setMinute(final Date date, final int value)
    {
        return setInternal(date, Calendar.MINUTE, value);
    }
    
    /**
     * Sets the second field to a date returning a new object. The original date
     * object is unchanged.
     * 
     * @param date
     *            the date, not null
     * @param value
     *            the value to set
     * @return a new Date object set with the specified value
     */
    public static Date setSecond(final Date date, final int value)
    {
        return setInternal(date, Calendar.SECOND, value);
    }
    
    /**
     * Sets the millisecond field to a date returning a new object. The original
     * date object is unchanged.
     * 
     * @param date
     *            the date, not null
     * @param value
     *            the value to set
     * @return a new Date object set with the specified value
     */
    public static Date setMillisecond(final Date date, final int value)
    {
        return setInternal(date, Calendar.MILLISECOND, value);
    }
    
    /**
     * Sets the month field to a date returning a new object. The original date
     * object is unchanged.
     * 
     * @param date
     *            the date, not null
     * @param value
     *            the value to set
     * @return a new Date object set with the specified value
     */
    public static Date setMonth(final Date date, final int value)
    {
        return setInternal(date, Calendar.MONTH, value);
    }
    
    /**
     * Sets the year field to a date returning a new object. The original date
     * object is unchanged.
     * 
     * @param date
     *            the date, not null
     * @param value
     *            the value to set
     * @return a new Date object set with the specified value
     */
    public static Date setYear(final Date date, final int value)
    {
        return setInternal(date, Calendar.YEAR, value);
    }
    
    /**
     * Parses a string representing a date by default date pattern.
     * 
     * @param dateStr
     *            the string representing a date
     * @return a Date object
     * @see { SimpleDateFormat#parse(String)}
     */
    public static Date parseDate(final String dateStr)
    {
        return parse(dateStr, DEFAULT_DATE_FORMAT);
    }
    
    /**
     * Parses a string representing a date by default date time pattern.
     * 
     * @param dateStr
     *            the string representing a date
     * @return a Date object
     * @see { SimpleDateFormat#parse(String)}
     */
    public static Date parseDatetime(final String dateStr)
    {
        return parse(dateStr, DEFAULT_DATE_TIME_FORMAT);
    }
    
    /**
      * Parses a string representing a date by default date time pattern.
      * 
      * @param dateStr
      *            the string representing a date
      * @return a Date object
      * @see { SimpleDateFormat#parse(String)}
      */
    public static Date parseDateMinTime(final String dateStr)
    {
        return parse(dateStr, DEFAULT_DATE_TIME_MIN_FORMAT);
    }
    
    /**
     * Parses a string representing a date by default date time pattern.
     * 
     * @param dateStr
     *            the string representing a date
     * @return a Date object
     * @see { SimpleDateFormat#parse(String)}
     */
    public static Date parseDatetimeSearch(final String dateStr)
    {
        return parse(dateStr, DEFAULT_DATE_TIME_SEARCH_FORMAT);
    }
    
    /**
     * Parses a string representing a date by specified date pattern.
     * 
     * @param dateStr
     *            the string representing a date
     * @param format
     *            the specified date pattern
     * @return a Date object
     * @see { SimpleDateFormat#parse(String)}
     */
    public static Date parse(final String dateStr, final String format)
    {
        try
        {
            return new SimpleDateFormat(format).parse(dateStr);
        }
        catch (ParseException e)
        {
            throw new DateFormatException("exception", e);
        }
    }
    
    /**
     * Formats a date/time into default date pattern.
     * 
     * @param date
     *            the date to format
     * @return the formatted date
     */
    public static String formatDate(final Date date)
    {
        return format(date, DEFAULT_DATE_FORMAT);
    }
    
    /**
     * Formats a date/time into default date time pattern.
     * 
     * @param date
     *            the date/time to format
     * @return the formatted date
     */
    public static String formatDatetime(final Date date)
    {
        if (null == date)
        {
            return "";
        }
        return format(date, DEFAULT_DATE_TIME_FORMAT);
    }
    
    /**
      * Formats a date/time into default date time pattern.
      * 
      * @param date
      *            the date/time to format
      * @return the formatted date
      */
    public static String formatDateMinTime(final Date date)
    {
        return format(date, DEFAULT_DATE_TIME_MIN_FORMAT);
    }
    
    /**
     * Formats a date/time into a specified date pattern.
     * 
     * @param date
     *            the date to format
     * @param format
     *            the pattern to use to format the date
     * @return the formatted date
     */
    public static String format(final Date date, final String format)
    {
        return new SimpleDateFormat(format).format(date);
    }
    
    /**
     * Formats a millisecond value to a specified date pattern.
     * 
     * @param time
     *            the millisecond value to format
     * @param format
     *            the pattern to use to format the date
     * @return the formatted date
     */
    public static String format(final long time, final String format)
    {
        return new SimpleDateFormat(format).format(time);
    }
    
    /**
     * Convert CST time (in default date time format) to GMT format.
     * 
     * @param cstDateStr
     *            CST time (in default date time format)
     * @return GMT time string
     */
    public static String convertCST2GMT(final String cstDateStr)
    {
        Date date = parseDatetime(cstDateStr);
        DateFormat fmt = new SimpleDateFormat(GMT_FORMAT, Locale.US);
        fmt.setTimeZone(TimeZone.getTimeZone("GMT"));
        return fmt.format(date);
    }
    
    /**
     * Convert GTM time to CST time (in default date time format).
     * 
     * @param gtmDateStr
     *            GMT time (in GMT format)
     * @return CST time string
     */
    public static String convertGTM2CST(final String gtmDateStr)
    {
        DateFormat fmt = new SimpleDateFormat(GMT_FORMAT, Locale.US);
        Date date;
        try
        {
            date = fmt.parse(gtmDateStr);
        }
        catch (ParseException e)
        {
            throw new DateFormatException("exception", e);
        }
        fmt = new SimpleDateFormat(DEFAULT_DATE_TIME_FORMAT, Locale.US);
        fmt.setTimeZone(TimeZone.getTimeZone("GMT+8"));
        return fmt.format(date);
    }
    
    /**
     * 判断系统日期是否在有效期之内
     * 
     * @param startDate
     * @param endDate
     * @return
     */
    public static boolean isValidDate(Date startDate, Date endDate)
    {
        
        if (null != startDate && null != endDate)
        {
            return System.currentTimeMillis() >= startDate.getTime()
                    && endDate.getTime() >= System.currentTimeMillis();
        }
        
        if (null != endDate)
        {
            return endDate.getTime() >= System.currentTimeMillis();
        }
        
        return false;
        
    }
    
    /**
     * 日期比较
     * 
     * @param  startDate
     * @param  endDate
     * 
     * @return 当endDate大于等于startDate是返回true
     */
    public static boolean compareDate(Date startDate, Date endDate)
    {
        return startDate.getTime() <= endDate.getTime();
    }
    
    /**
     * 获取当前时间
     * @return
     */
    public static Date getCurrentDate()
    {
        return new Date();
    }
    
    //获取当前日期　　如：[2014年7月9日]
    public static String getDate()
    {
        Calendar startCal = Calendar.getInstance();
        int year = startCal.get(Calendar.YEAR);
        int month = startCal.get(Calendar.MONTH) + 1;
        int day = startCal.get(Calendar.DATE);
        String startDate = year + "年" + month + "月" + day + "日";
        return startDate;
    }
    
    //获取当前日期，英文格式[July 9, 2014]
    public static String getEnglishDate()
    {
        Calendar startCal = Calendar.getInstance();
        int year = startCal.get(Calendar.YEAR);
        int month = startCal.get(Calendar.MONTH) + 1;
        int day = startCal.get(Calendar.DATE);
        String startDate = getEnglishMonth(month) + " " + day + ", " + year;
        return startDate;
    }
    
    /**
     * 获取英文月
     * @param month
     * @return
     */
    public static String getEnglishMonth(int month)
    {
        String month_en = "";
        
        switch (month)
        {
            case 1:
            {
                month_en = "January";
                break;
            }
            case 2:
            {
                month_en = "February";
                break;
            }
            case 3:
            {
                month_en = "March";
                break;
            }
            case 4:
            {
                month_en = "April";
                break;
            }
            case 5:
            {
                month_en = "May";
                break;
            }
            case 6:
            {
                month_en = "June";
                break;
            }
            case 7:
            {
                month_en = "July";
                break;
            }
            case 8:
            {
                month_en = "August";
                break;
            }
            case 9:
            {
                month_en = "September";
                break;
            }
            case 10:
            {
                month_en = "October";
                break;
            }
            case 11:
            {
                month_en = "November";
                break;
            }
            case 12:
            {
                month_en = "December";
                break;
            }
        }
        
        return month_en;
    }
    
    //获取一年的所有周
    public static List<Map<String, String>> getWeekOfYearWithFirstAndLastDay(
            int year)
    {
        List<Map<String, String>> weekList = new ArrayList<Map<String, String>>();
        
        int maxWeekNumOfYear = getMaxWeekNumOfYear(year);
        maxWeekNumOfYear = maxWeekNumOfYear + 1;
        
        String firstDayOfWeek = "";
        String lastDayOfWeek = "";
        for (int week = 1; week <= maxWeekNumOfYear; week++)
        {
            // 周的第一天
            if (1 == week)
            {
                // 第一周取1月1日为第一天
                firstDayOfWeek = String.valueOf(year) + "-01-01";
            }
            else
            {
                // 取周一为第一天
                firstDayOfWeek = formatDate(getFirstDayOfWeek(year, week));
            }
            
            //周的最后天
            if (maxWeekNumOfYear == week)
            {
                // 最后一周取12月31日为最后一天
                lastDayOfWeek = String.valueOf(year) + "-12-31";
            }
            else
            {
                lastDayOfWeek = formatDate(getLastDayOfWeek(year, week));
            }
            
            Map<String, String> map = new HashMap<String, String>();
            map.put("week", String.valueOf(week));
            map.put("fweek", String.format("%02d", week));
            map.put("first", firstDayOfWeek);
            map.put("ffirst", firstDayOfWeek.substring(5));
            map.put("last", lastDayOfWeek);
            map.put("flast", lastDayOfWeek.substring(5));
            
            weekList.add(map);
        }
        
        return weekList;
    }
    
    //获取当前时间所在年的周数
    public static int getWeekOfYear(Date date)
    {
        Calendar c = Calendar.getInstance();
        c.setFirstDayOfWeek(Calendar.MONDAY);
        c.setMinimalDaysInFirstWeek(7);
        c.setTime(date);
        return c.get(Calendar.WEEK_OF_YEAR);
    }
    
    //获取当前时间所在年的最大周数
    public static int getMaxWeekNumOfYear(int year)
    {
        Calendar c = Calendar.getInstance();
        c.set(year, Calendar.DECEMBER, 31, 23, 59, 59);
        return getWeekOfYear(c.getTime());
    }
    
    //获取某年的第几周的开始日期
    public static Date getFirstDayOfWeek(int year, int week)
    {
        Calendar c = Calendar.getInstance();
        c.set(Calendar.YEAR, year);
        c.set(Calendar.MONTH, Calendar.JANUARY);
        c.set(Calendar.DATE, 1);
        Calendar cal = (Calendar) c.clone();
        cal.add(Calendar.DATE, week * 7 - 7);
        
        return getFirstDayOfWeek(cal.getTime());
    }
    
    //获取某年的第几周的结束日期
    public static Date getLastDayOfWeek(int year, int week)
    {
        Calendar c = Calendar.getInstance();
        c.set(Calendar.YEAR, year);
        c.set(Calendar.MONTH, Calendar.JANUARY);
        c.set(Calendar.DATE, 1);
        Calendar cal = (Calendar) c.clone();
        cal.add(Calendar.DATE, week * 7 - 7);
        
        return getLastDayOfWeek(cal.getTime());
    }
    
    //获取当前时间所在周的开始日期
    public static Date getFirstDayOfWeek(Date date)
    {
        Calendar c = Calendar.getInstance();
        c.setFirstDayOfWeek(Calendar.MONDAY);
        c.setTime(date);
        c.set(Calendar.DAY_OF_WEEK, c.getFirstDayOfWeek());//Monday
        return c.getTime();
    }
    
    //获取当前时间所在周的结束日期
    public static Date getLastDayOfWeek(Date date)
    {
        Calendar c = Calendar.getInstance();
        c.setFirstDayOfWeek(Calendar.MONDAY);
        c.setTime(date);
        c.set(Calendar.DAY_OF_WEEK, c.getFirstDayOfWeek() + 6);//Sunday
        return c.getTime();
    }
}
