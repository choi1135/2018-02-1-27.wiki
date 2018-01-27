@Deprecated
public class PropertiesUtils
{
    /**
     * 日志管理
     */
    private static final Logger logger = LoggerFactory.getLogger(PropertiesUtils.class);
    
    /**
     * PROPERTIES_MAP
     */
    private static final Map<String, Properties> PROPERTIES_MAP = new HashMap<String, Properties>();
    
    /**
     * EMPTY_PROPERTIES
     */
    private static final Properties EMPTY_PROPERTIES = new Properties();
    
    /**
     * <read common_pros from filePath>
     * <功能详细描述>
     * @param filePath
     * @return
     * @see [类、类#方法、类#成员]
     */
    public static Properties readProperties(String filePath)
    {
        return readProperties(filePath, false);
    }
    
    /**
     * <read common_pros from filePath>
     * <功能详细描述>
     * @param filePath
     * @param 每次读取最新的配置文件
     * @return
     * @see [类、类#方法、类#成员]
     */
    public static Properties readProperties(String filePath, boolean reload)
    {
        if (filePath == null || filePath.length() == 0)
        {
            return EMPTY_PROPERTIES;
        }
        if (!PROPERTIES_MAP.containsKey(filePath) || reload)
        {
            Properties props = loadProperties(filePath);
            PROPERTIES_MAP.put(filePath, props);
            return props;
        }
        else
        {
            return PROPERTIES_MAP.get(filePath);
        }
        
    }
    
    /** 
     * <load resources from fileName>
     * @param fileName
     * @return [参数说明]
     *
     * @author l00381770
     * @dateTime 2017年5月10日 下午8:36:43
     */
    private static Properties loadProperties(String fileName)
    {
        Properties props = new Properties();
        Reader in = null;
        InputStream resourceAsStream = null;
        try
        {
            resourceAsStream = Thread.currentThread().getContextClassLoader().getResourceAsStream(fileName);
            in = new InputStreamReader(resourceAsStream, "UTF-8");
            props.load(in);
        }
        catch (Exception e)
        {
            CodeCCUtils.errorLog(logger, "Exception", e);
        }
        finally
        {
            if (in != null)
            {
                IOUtils.closeQuietly(resourceAsStream);
                IOUtils.closeQuietly(in);
            }
        }
        return props;
    }
    
}