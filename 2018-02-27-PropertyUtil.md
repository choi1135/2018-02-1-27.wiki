package com.huawei.netcare.lib.util;

import java.util.HashMap;
import java.util.Map;
import java.util.Properties;

import org.apache.commons.configuration.Configuration;
import org.apache.commons.configuration.PropertiesConfiguration;
import org.apache.commons.lang.StringUtils;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

/**
 * 
 * <一句话功能简述>
 * <功能详细描述>
 * 

public class PropertyUtil
{
    
    /**
     * 日志管理
     */
    private static final Logger logger = LoggerFactory.getLogger(PropertyUtil.class);
    
    
    /**
     *PROPERTIES_MAP
     */
    private static final Map<String, Configuration> CONFIG_MAP = new HashMap<String, Configuration>();
    
    /**
     * <获取配置>
     * <功能详细描述>
     * @param fileName
     * @return [参数说明]
     *
     * @author s00357462
     * @dateTime 2017年11月21日 下午8:25:08
     */
    public static Configuration getPropertyConfig(String fileName)
    {
        Configuration config = new PropertiesConfiguration();
        if (StringUtils.isBlank(fileName))
        {
            return config;
        }
        try
        {
            if(CONFIG_MAP.containsKey(fileName))
            {
                config =  CONFIG_MAP.get(fileName);
            }
            else
            {
                config = new PropertiesConfiguration(fileName);
                CONFIG_MAP.put(fileName, config);
            }
        }
        catch (Exception e)
        {
            CodeCCUtils.errorLog(logger, "getPropertyConfig Exception:", e);
        }
        return config;
    }
    
    /**
     * <获取配置项，无默认值>
     * <功能详细描述>
     * @param config
     * @param property
     * @return [参数说明]
     *
     * @author s00357462
     * @dateTime 2017年11月21日 下午8:37:19
     */
    public static String getPropertyValue(Configuration config, String property)
    {
        return getPropertyValue(config, property, null);
    }
    
    /**
     * <获取配置项，有默认值>
     * <功能详细描述>
     * @param config
     * @param property
     * @param defaultValue
     * @return [参数说明]
     *
     * @author s00357462
     * @dateTime 2017年11月21日 下午8:37:44
     */
    public static String getPropertyValue(Configuration config, String property, String defaultValue)
    {
        if (config == null || StringUtils.isBlank(property))
        {
            return defaultValue;
        }
        Object obj = config.getProperty(property);
        
        return (obj == null ? defaultValue : obj.toString());
    }
    
    /**
     * <根据文件路径获取配置文件，无默认值>
     * <功能详细描述>
     * @param fileName
     * @param property
     * @return [参数说明]
     *
     * @author s00357462
     * @dateTime 2017年11月21日 下午8:40:54
     */
    public static String getPropertyValue(String fileName, String property)
    {
        return getPropertyValue(fileName, property, null);
    }
    
    /**
     * <根据文件路径获取配置文件，有默认值>
     * <功能详细描述>
     * @param fileName
     * @param property
     * @param defaultValue
     * @return [参数说明]
     *
     * @author s00357462
     * @dateTime 2017年11月21日 下午8:38:11
     */
    public static String getPropertyValue(String fileName, String property, String defaultValue)
    {
        Configuration config = getPropertyConfig(fileName);
        return getPropertyValue(config, property, defaultValue);
    }
    
    /**
     * <根据文件路径获取配置文件，有默认值>
     * <功能详细描述>
     * @param fileName
     * @param property
     * @param defaultValue
     * @return [参数说明]
     *
     * @author s00357462
     * @dateTime 2017年11月21日 下午8:38:11
     */
    public static Properties getProperties(String fileName)
    {
        Configuration config = getPropertyConfig(fileName);
        Properties pro = new Properties();
        config.getKeys().forEachRemaining((s)->pro.put(s, config.getString(s)));
        return pro;
    }
}
