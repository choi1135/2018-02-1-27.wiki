package com.huawei.netcare.lib.util;

import java.io.BufferedOutputStream;
import java.io.File;
import java.io.IOException;
import java.nio.channels.Channels;
import java.nio.channels.SeekableByteChannel;
import java.nio.file.FileSystem;
import java.nio.file.FileSystems;
import java.nio.file.Files;
import java.nio.file.LinkOption;
import java.nio.file.Path;
import java.nio.file.Paths;
import java.nio.file.StandardOpenOption;
import java.nio.file.attribute.BasicFileAttributes;
import java.nio.file.attribute.FileAttribute;
import java.nio.file.attribute.PosixFileAttributes;
import java.nio.file.attribute.PosixFilePermission;
import java.nio.file.attribute.PosixFilePermissions;
import java.nio.file.attribute.UserPrincipal;
import java.nio.file.attribute.UserPrincipalLookupService;
import java.util.EnumSet;
import java.util.Set;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

import org.apache.commons.io.FileUtils;
import org.apache.commons.lang.StringUtils;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.web.util.HtmlUtils;

import com.huawei.netcare.lib.basic.util.FileUtilEx;

/**
 * @author lKF17062
 *
 * 该类用于安全整改对各种参数进行安全性校验，以防止SQL注入、跨站脚本
 * 
 * 
 * 窗口 > 首选项 > Java > 代码生成 > 代码和注释
 */
public abstract class SecurityString
{
    
    // sql 注入关键字
    private static String sqlInjectionStr =
        "'|and|exec|insert|select|delete|update|count|*|%|chr|mid|master|truncate|char|declare|; |or|-|+";
    
    private static final int STRING_BUILDER_MAX_SIZE = 8 * 1024;//gequan StringBuilder初始化长度
    
    /**
     * CommandInjectChar
     */
    private static final char[] COMMANDINJECTCHARS = new char[] {'|', '\'', '&', ';'};
    
    /**
     *  Unsafe Cookie Value
     */
    private static final String[] UNSAFE_COOKIE_STRING = new String[] {"\n", "\r", "=", ":", "%0d", "%0a"};
    
    protected static final Logger LOG = LoggerFactory.getLogger(SecurityString.class);
    
    /**
     * 防止跨站脚本攻击
     * Note: 把文本格式转换成Html格式显示
     *       替换内部的空格和回车，添加<BR>
     *
     * @param  str String --待格式化的字符串
     * @return String
     */
    public static String getHtml(String str)
    {
        //过滤敏感字符
        str = filter(str);
        if (str != null)
        {
            return str.replaceAll("\r\n", "<BR>");
        }
        else
        {
            return "&nbsp;";
        }
    }
    
    /**
     * 防止跨站脚本攻击,不影响空判断
     */
    public static String getHtmlStr(String str)
    {
        //过滤敏感字符
        str = filter(str);
        if (str != null)
        {
            return str.replaceAll("\r\n", "<BR>");
        }
        else
        {
            return str;
        }
    }
    
    /**
     * 防止跨站脚本攻击
     * 过滤敏感字符
     * 将HTML特殊字符转换为相应的实体字符。
     * Filter the specified string for characters that are sensitive to
     * HTML interpreters, returning the string with these characters replaced
     * by the corresponding character entities.
     *
     * @param value The string to be filtered and returned
     */
    public static String filter(String value)
    {
        
        if (value == null || value.length() == 0)
        {
            return value;
        }
        
        String filter = null;
        
        value = value.replace("\r", "");
        value = value.replace("\n", "");
        
        filter = HtmlUtils.htmlEscape(value);
        return filter;
    }
    
    public static String filter(String valueStr, String encoding)
    {
        
        if (valueStr == null || valueStr.length() == 0)
        {
            return valueStr;
        }
        
        String filter = null;
        
        valueStr = valueStr.replace("\r", "");
        valueStr = valueStr.replace("\n", "");
        
        filter = HtmlUtils.htmlEscape(valueStr, encoding);
        return filter;
    }
    
    /**
     * 对产品线和产品族中的实体码进行转码
     * 转码敏感字符
     * 将实体码转换为对应的特殊字符
     * Filter the specified string for characters that are sensitive to
     * HTML interpreters, returning the string with these characters replaced
     * by the corresponding character entities.
     *
     * @param value The string to be filtered and returned
     */
    public static String reverseNaviItem(String value)
    {
        
        if (value == null || value.length() == 0)
        {
            return value;
        }
        
        value = value.replaceAll("&#40;", "(");
        value = value.replaceAll("&#41;", ")");
        value = value.replaceAll("&#60;", "<");
        value = value.replaceAll("&#62;", ">");
        value = value.replaceAll("&amp;", "&");
        value = value.replaceAll("&#34;", "\"");
        value = value.replaceAll("&#39;", "\'");
        
        return value;
    }
    
    /**
     * 对标题的双引号及'/'进行转义
     * 
     * 
     * Filter the specified string for characters that are sensitive to
     * HTML interpreters, returning the string with these characters replaced
     * by the corresponding character entities.
     *
     * @param value The string to be filtered and returned
     */
    public static String filterTitle(String value)
    {
        if (value == null || value.length() == 0)
        {
            return value;
        }
        StringBuffer result = null;
        for (int i = 0; i < value.length(); i++)
        {
            if (value.charAt(i) == '"')
            {
                if (result == null)
                {
                    result = new StringBuffer(value.length() + 50);
                }
                result.append("\\");
                result.append(value.charAt(i));
            }
            else
            {
                if (result == null)
                {
                    result = new StringBuffer(value.length() + 50);
                }
                result.append(value.charAt(i));
            }
        }
        return result == null ? value : result.toString();
        
    }
    
    /**
     * 对标题的双引号进行实体码转义
     * 
     * 
     * Filter the specified string for characters that are sensitive to
     * HTML interpreters, returning the string with these characters replaced
     * by the corresponding character entities.
     *
     * @param value The string to be filtered and returned
     */
    public static String filterQuotation(String value)
    {
        if (value == null || value.length() == 0)
        {
            return value;
        }
        value = value.replaceAll("\"", "&#34;");
        return value;
    }
    
    /**
     * 防止SQL注入
     * 验证字符类型不能包含特殊字符
     * 检测单引号和一些SQL关键字
     *
     * @param string
     * @return
     */
    public static boolean checkNonlicetCharacters(String string)
    {
        boolean flag = false;
        //过滤关键字-*
        if (StringUtils.isNotBlank(string))
        {
            
            String lowerCase = StringUtil.toLowerCase(string);
            
            if (lowerCase.indexOf("'") >= 0)
            {
                flag = true;
            }
        }
        return flag;
    }
    
    public static boolean checkNonlicetCharacters(String[] strArray)
    {
        boolean flag = false;
        for (int i = 0, j = strArray.length; i < j; i++)
        {
            //过滤关键字
            String strPar = strArray[i];
            // 不许出现单引号"(", "%", "/*", "*/",
            
            if (null != strPar)
            {
                if (strPar.indexOf("'") >= 0)
                {
                    flag = true;
                }
            }
            
        }
        
        return flag;
    }
    
    /**
     * 防止SQL注入
     * 将拼接SQL参数中的单个单引号替换成两个单引号，仅用于动态拼接SQL且使用Statement的情况
     * 使用PreparedStatement时不需要调用此方法
     *
     *
     * @param string
     * @return
     */
    public static String getValidSQLPara(String string)
    {
        if (string == null || string.length() == 0)
        {
            return string;
        }
        return string.replaceAll("'", "''");
    }
    
    /**
     * 防止跨站脚本攻击
     * 过滤敏感字符
     * 将HTML特殊字符转换为相应的实体字符。
     * Filter the specified string for characters that are sensitive to
     * HTML interpreters, returning the string with these characters replaced
     * by the corresponding character entities.
     * @author yKF31131   2011-3-17  将双引号去除掉，因为是JSON对象，会导致json解析错误，最后返回一个json对象。
     *
     * @param value The string to be filtered and returned
     */
    public static String filterToString(String value)
    {
        if (value == null)
        {
            return "";
        }
        //fortify修改 , 确保要过滤的值不能太长
        if (value.length() > STRING_BUILDER_MAX_SIZE)
        {
            value = StringUtils.substring(value, 0, STRING_BUILDER_MAX_SIZE);
        }
        return toFilter(value);
    }
    
    /**
     * 对标题的/进行转义\/
     * 
     * 
     * Filter the specified string for characters that are sensitive to
     * HTML interpreters, returning the string with these characters replaced
     * by the corresponding character entities.
     *
     * @param value The string to be filtered and returned
     */
    public static String filterBias(String value)
    {
        if (value == null || value.length() == 0)
        {
            return value;
        }
        
        StringBuffer result = null;
        for (int i = 0; i < value.length(); i++)
        {
            if (value.charAt(i) == '/')
            {
                if (result == null)
                {
                    result = new StringBuffer(value.length() + 50);
                }
                result.append("\\/");
            }
            else
            {
                if (result == null)
                {
                    result = new StringBuffer(value.length() + 50);
                }
                result.append(value.charAt(i));
            }
        }
        return result == null ? value : result.toString();
        
    }
    
    /**
     * <过滤字符>
     * <功能详细描述>
     * @param value
     * @return
     * @see [类、类#方法、类#成员]
     */
    private static String toFilter(String originValue)
    {
        if (StringUtils.isBlank(originValue))
        {
            originValue = "";
        }
        StringBuilder filteredBuilder = new StringBuilder();
        for (int i = 0; i < originValue.length(); i++)
        {
            switch (originValue.charAt(i))
            {
                case '<':
                    filteredBuilder.append("&lt;");
                    break;
                case '>':
                    filteredBuilder.append("&gt;");
                    break;
                case '\'':
                    filteredBuilder.append("&#x27;");
                    break;
                default:
                    filteredBuilder.append(originValue.charAt(i));
                    break;
            }
        }
        return filteredBuilder.toString();
    }
    
    /**
     * <一句话功能简述>
     * <功能详细描述>
     * @param value
     * @param length
     * @return
     * @see [类、类#方法、类#成员]
     */
    public static String subString(String value, int length)
    {
        
        String retstr = "";
        if (value == null || value.equals(""))
        {
            return retstr;
        }
        
        String chinese = "[u0391-uFFE5]";
        int valueLength = 0;
        int strLen = value.length();
        
        for (int i = 0; i < strLen; i++)
        {
            /* 获取一个字符 */
            String temp = value.substring(i, i + 1);
            /* 判断是否为中文字符 */
            valueLength++;
            if (!temp.matches(chinese))
            {
                valueLength++;
            }
            if (valueLength > length)
            {
                retstr = retstr.concat("...");
                return retstr;
            }
            retstr = retstr.concat(temp);
        }
        return retstr;
    }
    
    /**
     * 判断是否含有sql注入语句
     * @param strValue
     * @return
     */
    public static boolean isSqlInjection(String strValue)
    {
        
        // 若是null 或者 “ ” ，直接返回
        if (StringUtils.isBlank(strValue))
        {
            return false;
        }
        
        String lowerValue = StringUtil.toLowerCase(strValue);
        String[] arrKeyword = StringUtils.split(sqlInjectionStr, "|");
        
        if (null == arrKeyword)
        {
            return false;
        }
        
        for (String keyword : arrKeyword)
        {
            if (lowerValue.indexOf(keyword) >= 0)
            {
                return true;
            }
            
        }
        
        return false;
    }
    
    /**
     * 将dao中使用like的时候将内容转义，可以转义'\','%','_'
     * 
     * @param content 转义前的字符串
     * @return String 转义后的字符串
     */
    public static String escapeForDaoLike(String content)
    {
        // 转义前的字符串不为空，执行替换操作
        if (!StringUtils.isBlank(content))
        {
            content = content.replace("\\", "\\\\");
            content = content.replace("%", "\\%");
            content = content.replace("_", "\\_");
            return content;
        }
        return "";
    }
    
    /**
     * <一句话功能简述>
     * <功能详细描述>
     * @param path
     * @return
     * @see [类、类#方法、类#成员]
     */
    public static BufferedOutputStream getOutPutStreamByFileName(String path)
    {
        return getOutPutStreamByFileName(path, false);
    }
    
    /**
     * 获取输出流
     * @param path
     * @param isAppended
     * @return
     */
    public static BufferedOutputStream getOutPutStreamByFileName(String path, boolean isAppended)
    {
        if (StringUtils.isBlank(path))
        {
            return null;
        }
        
        boolean isPosix = FileSystems.getDefault().supportedFileAttributeViews().contains("posix");
        if (!isPosix)
        {
            return new BufferedOutputStream(FileUtilEx.getFileOutputStream(FileUtilEx.getFileExt(path), isAppended));
        }
        
        Path fpath = null;
        try
        {
            fpath = Paths.get(FileUtils.getFile(path).getCanonicalPath());
        }
        catch (IOException e)
        {
            CodeCCUtils.errorLog(LOG, "Exception", e);
        }
        EnumSet<StandardOpenOption> options = null;
        if (isAppended)
        {
            options = EnumSet.of(StandardOpenOption.CREATE, StandardOpenOption.APPEND);
        }
        else
        {
            options = EnumSet.of(StandardOpenOption.CREATE, StandardOpenOption.WRITE);
        }
        
        Set<PosixFilePermission> perms = PosixFilePermissions.fromString("rw-r--r--");
        FileAttribute<Set<PosixFilePermission>> attr = PosixFilePermissions.asFileAttribute(perms);
        
        BufferedOutputStream out = null;
        try
        {
            SeekableByteChannel sbcDirPath = Files.newByteChannel(fpath, options, attr);
            out = new BufferedOutputStream(Channels.newOutputStream(sbcDirPath));
        }
        catch (IOException p)
        {
            CodeCCUtils.errorLog(LOG, "SecurityString.getOutPutStreamByFileName error.", p);
        }
        
        return out;
    }
    
    /**
     * <一句话功能简述>
     * <功能详细描述>
     * @param file
     * @return
     * @see [类、类#方法、类#成员]
     */
    public static BufferedOutputStream getOutPutStreamByFileName(File file)
    {
        
        String path = "";
        try
        {
            path = file.getCanonicalPath();
        }
        catch (IOException p)
        {
            CodeCCUtils.errorLog(LOG, "SecurityString.getOutPutStreamByFileName error.", p);
        }
        return getOutPutStreamByFileName(path, false);
    }
    
    /** 
     * 过滤不安全的特殊字符
     * <功能详细描述>
     * @param value 将要设置到HTTP Response头部的值
     * @return 过滤后的值
     * @see [类、类#方法、类#成员]
     */
    public static final String getSafeHeaderValue(String orgValue)
    {
        if (StringUtils.isEmpty(orgValue))
        {
            return orgValue;
        }
        String newValue = orgValue;
        for (String c : UNSAFE_COOKIE_STRING)
        {
            newValue = StringUtils.remove(newValue, c);
        }
        return newValue;
    }
    
    /**
     * <一句话功能简述>
     * <功能详细描述>
     * @param fileName
     * @return
     * @see [类、类#方法、类#成员]
     */
    public static final String getDownloadFileName(String fileName)
    {
        char node = '_';
        if (StringUtils.isEmpty(fileName))
        {
            return Character.getName(node);
        }
        //特殊符号使用下划线'_'代替  
        fileName = fileName.replace('\\', node);
        fileName = fileName.replace('/', node);
        fileName = fileName.replace(':', node);
        fileName = fileName.replace('"', node);
        fileName = fileName.replace('?', node);
        fileName = fileName.replace('*', node);
        fileName = fileName.replace('<', node);
        fileName = fileName.replace('>', node);
        fileName = fileName.replace('|', node);
        fileName = fileName.replace(';', node);
        fileName = fileName.replace("—", "-");
        fileName = fileName.replace("–", "-");
        fileName = fileName.replace("\n", " ");
        fileName = fileName.replaceAll("[\uFFF0-\uFFFF]+", "_");
        
        return fileName;
    }
    
    /**
     * 判断是否是安全路径
     * @param filePath
     * @return
     */
    public static boolean isSafePath(final String filePath)
    {
        final Pattern pattern = Pattern.compile("(.*([/\\\\]{1}[\\.\\.]{1,2}|[\\.\\.]{1,2}[/\\\\]{1}|\\.\\.).*|\\.)");
        Matcher matcher = pattern.matcher(filePath);
        boolean isSafe = !matcher.matches();
        return isSafe;
    }
    
    /**
     * 
     * @param filepath
     * @return
     */
    public static File getSecurityFile(String filepath)
    {
        String canonicalPath;
        try
        {
            canonicalPath = (FileUtils.getFile(filepath)).getCanonicalPath();
        }
        catch (IOException e)
        {
            CodeCCUtils.errorLog(LOG, "in getSecurityFile(): getCanonicalPath exception.", e);
            return null;
        }
        
        canonicalPath = checkFilepath(canonicalPath);
        if (!isInSecureDir(Paths.get(canonicalPath)))
        {
            return null;
        }
        
        if (!checkIsRegularFile(Paths.get(canonicalPath)))
        {
            return null;
        }
        
        return new File(canonicalPath);
    }
    
    /**
     * @param attributeFile
     * @return
     */
    public static String checkFilepath(String attributeFile)
    {
        String path = null;
        if (isSafePath(attributeFile))
        {
            path = attributeFile;
        }
        else
        {
            throw new RuntimeException("Invalid file path");
        }
        return path;
    }
    
    /**
     * 
     */
    public static boolean checkIsRegularFile(Path securityPath)
    {
        BasicFileAttributes attr;
        try
        {
            attr = Files.readAttributes(securityPath, BasicFileAttributes.class, LinkOption.NOFOLLOW_LINKS);
            // Check
            if (!attr.isRegularFile())
            {
                CodeCCUtils.errorLog(LOG, "Not a regular file", null);
                return false;
            }
        }
        catch (IOException e)
        {
            CodeCCUtils.errorLog(LOG, "Regular file error", e);
        }
        return true;
    }
    
    /**
     * 判断安全路径
     * @param file
     * @return
     */
    public static boolean isInSecureDir(Path path)
    {
        if (path == null)
        {
            return false;
        }
        
        boolean bFlag = true;
        
        if (isWindows())
        {
            bFlag = true;
        }
        else
        {
            bFlag = isInSecureDir(path, null);
        }
        
        return bFlag;
    }
    
    /**
     * filterCommandInjectChar
     * <功能详细描述>
     * @param str
     * @return
     * @see [类、类#方法、类#成员]
     */
    public static final String filterCommandInjectChar(String str)
    {
        if (str == null)
        {
            return null;
        }
        StringBuilder sb = new StringBuilder();
        for (char c : str.toCharArray())
        {
            boolean injectFlag = false;
            for (int i = 0; i < COMMANDINJECTCHARS.length; i++)
            {
                if (COMMANDINJECTCHARS[i] == c)
                {
                    injectFlag = true;
                    break;
                }
            }
            if (!injectFlag)
            {
                sb.append(c);
            }
        }
        return sb.toString();
    }
    
    /**
     * <一句话功能简述>
     * <功能详细描述>
     * @param file
     * @param user
     * @return
     * @see [类、类#方法、类#成员]
     */
    private static boolean isInSecureDir(Path file, UserPrincipal user)
    {
        return isInSecureDir(file, user, 5);
    }
    
    /**
     * <一句话功能简述>
     * <功能详细描述>
     * @return
     * @see [类、类#方法、类#成员]
     */
    private static boolean isWindows()
    {
        String osName = System.getProperties().getProperty("os.name");
        boolean isWindows = false;
        if (osName != null)
        {
            osName = StringUtil.toUpperCase(osName);
            if (osName.indexOf("WINDOWS") != -1)
            {
                isWindows = true;
            }
        }
        
        return isWindows;
    }
    
    /**
     * Indicates whether file lives in a secure directory relative to the
     * program's user
     * 
     * @param file
     *            Path to test
     * @param user
     *            User to test. If null, defaults to current user
     * @param symlinkDepth
     *            Number of symbolic links allowed
     * @return true if file's directory is secure
     */
    private static boolean isInSecureDir(Path file, UserPrincipal user, int symlinkDepth)
    {
        
        if (isWindows())
        {
            return true;
        }
        
        if (!file.isAbsolute())
        {
            file = file.toAbsolutePath();
        }
        if (symlinkDepth <= 0)
        {
            CodeCCUtils.errorLog(LOG, "symlinkDepth less than zero", null);
            return false;
        }
        // Get UserPincipal for specified user and superuser
        
        UserPrincipal root = getRootUsrByFile(file, "root");
        
        if (user == null)
        {
            user = getRootUsrByFile(file, System.getProperty("user.name"));
        }
        if (root == null || user == null)
        {
            return false;
        }
        // If any parent dirs (from root on down) are not secure,
        // dir is not secure
        return dirSecure(file, user, root, symlinkDepth);
        
    }
    
    /**
     * <一句话功能简述>
     * <功能详细描述>
     * @param file
     * @param pt
     * @return
     * @see [类、类#方法、类#成员]
     */
    private static UserPrincipal getRootUsrByFile(Path file, String pt)
    {
        Path rootPath = file.getRoot();
        if (rootPath != null)
        {
            FileSystem fileSystem = Paths.get(rootPath.toString()).getFileSystem();
            UserPrincipalLookupService upls = fileSystem.getUserPrincipalLookupService();
            UserPrincipal usr = null;
            
            try
            {
                usr = upls.lookupPrincipalByName(pt);
            }
            catch (IOException e)
            {
                CodeCCUtils.errorLog(LOG, "getRootUsrByFile exception", e);
                return null;
            }
            
            return usr;
        }
        return null;
    }
    
    /**
     * <一句话功能简述>
     * <功能详细描述>
     * @param file
     * @param user
     * @param root
     * @param symlinkDepth
     * @return
     * @see [类、类#方法、类#成员]
     */
    private static boolean dirSecure(Path file, UserPrincipal user, UserPrincipal root, int symlinkDepth)
    {
        for (int i = 1; i <= file.getNameCount(); i++)
        {
            
            Path pathRoot = file.getRoot();
            if (pathRoot != null)
            {
                Path partialPath = Paths.get(pathRoot.toString(), file.subpath(0, i).toString());
                
                try
                {
                    if (Files.isSymbolicLink(partialPath))
                    {
                        if (!isInSecureDir(Files.readSymbolicLink(partialPath), user, symlinkDepth - 1))
                        {
                            // Symbolic link, linked to dir not secure
                            CodeCCUtils.errorLog(LOG, "Symbolic link, linked to dir not secure", null);
                            return false;
                        }
                    }
                    else
                    {
                        if (!subCheck(user, root, partialPath))
                        {
                            return false;
                        }
                        
                    }
                }
                catch (IOException x)
                {
                    CodeCCUtils.errorLog(LOG, "isInSecureDir exception", x);
                    return false;
                }
            }
            
        }
        
        return true;
    }
    
    /**
     * <一句话功能简述>
     * <功能详细描述>
     * @param user
     * @param root
     * @param partialPath
     * @return
     * @see [类、类#方法、类#成员]
     */
    private static boolean subCheck(UserPrincipal user, UserPrincipal root, Path partialPath)
    {
        PosixFileAttributes attr = null;
        try
        {
            UserPrincipal owner = Files.getOwner(partialPath);
            boolean bUser = !user.equals(owner) && !root.equals(owner);
            if (bUser)
            {
                // dir owned by someone else, not secure
                CodeCCUtils.errorLog(LOG, "dir owned by someone else, not secure", null);
                
                return false;
            }
            attr = Files.readAttributes(partialPath, PosixFileAttributes.class);
        }
        catch (IOException e)
        {
            CodeCCUtils.errorLog(LOG, "readAttributes exception", e);
            return false;
        }
        Set<PosixFilePermission> perms = attr.permissions();
        boolean bPermiss =
            perms.contains(PosixFilePermission.GROUP_WRITE) || perms.contains(PosixFilePermission.OTHERS_WRITE);
        if (bPermiss)
        {
            // someone else can write files, not secure
            CodeCCUtils.errorLog(LOG, "someone else can write files, not secure", null);
            return false;
        }
        return true;
    }
}
