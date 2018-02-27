package com.huawei.netcare.lib.util;

import java.io.FileNotFoundException;
import java.net.BindException;
import java.security.acl.NotOwnerException;
import java.sql.SQLException;
import java.util.ConcurrentModificationException;
import java.util.MissingResourceException;
import java.util.jar.JarException;

import javax.naming.InsufficientResourcesException;

import org.apache.commons.lang.StringEscapeUtils;
import org.apache.commons.lang.StringUtils;
import org.slf4j.Logger;


public class CodeCCUtils
{
    //CSRFToken
    public static final String CT = "CT";
    
    /**
     * clear FORTIFY.System_Information_Leak--Internal & FORTIFY.System_Information_Leak
     * @param gol
     * @param msg
     * @param cause
     * @see [类、类#方法、类#成员]
     */
    public static void errorLog(Logger gol, String msg, Throwable cause)
    {
        if (StringUtils.isBlank(msg) || null == cause)
        {
            gol.error(clearLogForging(msg));
            return;
        }
        Throwable stacktraceinfo = cause.getCause();
        //根据Java安全编码规范附录C中的不可打印堆栈的异常单独捕获打印日志，不打印堆栈信息
        if (stacktraceinfo instanceof FileNotFoundException)
        {
            gol.error(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof JarException)
        {
            gol.error(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof MissingResourceException)
        {
            gol.error(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof NotOwnerException)
        {
            gol.error(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof ConcurrentModificationException)
        {
            gol.error(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof InsufficientResourcesException)
        {
            gol.error(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof BindException)
        {
            gol.error(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof OutOfMemoryError)
        {
            gol.error(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof StackOverflowError)
        {
            gol.error(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof SQLException)
        {
            gol.error(clearLogForging(msg));
        }
        else
        {
            gol.error(clearLogForging(msg), cause);
        }
    }
    
    /**
     * clear FORTIFY.System_Information_Leak--Internal & FORTIFY.System_Information_Leak
     * @param gol
     * @param msg
     * @param cause
     * @see [类、类#方法、类#成员]
     */
    public static void debugLog(Logger gol, String msg, Throwable cause)
    {
        if (StringUtils.isBlank(msg) || null == cause)
        {
            gol.debug(clearLogForging(msg));
            return;
        }
        Throwable stacktraceinfo = cause.getCause();
        //根据Java安全编码规范附录C中的不可打印堆栈的异常单独捕获打印日志，不打印堆栈信息
        if (stacktraceinfo instanceof FileNotFoundException)
        {
            gol.debug(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof JarException)
        {
            gol.debug(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof MissingResourceException)
        {
            gol.debug(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof NotOwnerException)
        {
            gol.debug(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof ConcurrentModificationException)
        {
            gol.debug(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof InsufficientResourcesException)
        {
            gol.debug(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof BindException)
        {
            gol.debug(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof OutOfMemoryError)
        {
            gol.debug(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof StackOverflowError)
        {
            gol.debug(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof SQLException)
        {
            gol.debug(clearLogForging(msg));
        }
        else
        {

            gol.debug(clearLogForging(msg), cause);

        }
    }
    
    /**
     * <一句话功能简述>
     * <功能详细描述>
     * @param gol
     * @param msg
     * @param arguments
     * @see [类、类#方法、类#成员]
     */
    public static void infoLog(Logger gol, String msg, Throwable cause)
    {
        if (StringUtils.isBlank(msg) || null == cause)
        {
            gol.info(clearLogForging(msg));
            return;
        }
        Throwable stacktraceinfo = cause.getCause();
        //根据Java安全编码规范附录C中的不可打印堆栈的异常单独捕获打印日志，不打印堆栈信息
        if (stacktraceinfo instanceof FileNotFoundException)
        {
            gol.info(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof JarException)
        {
            gol.info(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof MissingResourceException)
        {
            gol.info(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof NotOwnerException)
        {
            gol.info(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof ConcurrentModificationException)
        {
            gol.info(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof InsufficientResourcesException)
        {
            gol.info(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof BindException)
        {
            gol.info(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof OutOfMemoryError)
        {
            gol.info(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof StackOverflowError)
        {
            gol.info(clearLogForging(msg));
        }
        else if (stacktraceinfo instanceof SQLException)
        {
            gol.info(clearLogForging(msg));
        }
        else
        {
            gol.info(clearLogForging(msg), cause);
        }
    }
    
    /**
     * <一句话功能简述>
     * <功能详细描述>
     * @param gol
     * @param msg
     * @see [类、类#方法、类#成员]
     */
    public static void infoLog(Logger gol, String msg)
    {
        infoLog(gol,msg,null);
    }
    
    /**
     * <一句话功能简述>
     * <功能详细描述>
     * @param gol
     * @param msg
     * @see [类、类#方法、类#成员]
     */
    public static void debugLog(Logger gol, String msg)
    {
        debugLog(gol, msg, null);
    }
    
    /**
     * <一句话功能简述>
     * <功能详细描述>
     * @param gol
     * @param msg
     * @see [类、类#方法、类#成员]
     */
    public static void errorLog(Logger gol, String msg)
    {
        errorLog(gol, msg, null);
    }
    
    /**
     * clear FORTIFY.Log_Forging warning
     * @param message
     * @return
     * @see [类、类#方法、类#成员]
     */
    public static String clearLogForging(String message)
    {
        if (StringUtils.isBlank(message))
        {
            return message;
        }
        
        String clean = message.replace('\n', '_').replace('\r', '_');
        return clean;
    }
    
    /**
     * clear FORTIFY.Trust_Boundary_Violation
     * @param message
     * @return
     * @see [类、类#方法、类#成员]
     */
    public static String clearTrustViolation(String message)
    {
        if (StringUtils.isBlank(message))
        {
            return message;
        }
        String clean = StringEscapeUtils.escapeHtml(message);
        return clean;
    }
    
}
