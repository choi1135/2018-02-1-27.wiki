package com.huawei.netcare.lite.common.util;

import org.apache.commons.lang.StringUtils;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import com.huawei.netcare.lib.util.CodeCCUtils;
import com.huawei.netcare.lib.util.SecurityString;

/**
 * 
 * <对分页参数进行合法校验,包括对页码与每页显示条数的校验>
 * <功能详细描述>
 
 */
public class CheckPageParamUtil
{
    
    private static final Logger LOG = LoggerFactory.getLogger(CheckPageParamUtil.class);
    
    /**
     * <对分页显示的条数进行合法校验,默认每页显示10条>
     * <参数必须是正整数,且参数范围为 1-1000(包括1和1000)>
     * @param pageSize      正整数,默认为10
     * @param defaultValue  正整数
     * @return [返回值范围为1-1000,当传参非法时,返回默认值10]
     *
     * @author cWX467268
     * @dateTime 2017年11月2日 下午8:33:09
     */
    public static int checkPageSize(String pageSize, int defaultValue)
    {
        int defaltPageSize = 10;
        if(defaultValue >= 1 && defaultValue <= 1000)
        {
            defaltPageSize = defaultValue;
        }
        else
        {
            CodeCCUtils.infoLog(LOG,"the defaultValue is " + defaultValue + ", illegal param!");
        }
        
        if(StringUtils.isBlank(pageSize))
        {
            CodeCCUtils.infoLog(LOG,"the pageSize is blank.");
            return defaltPageSize;
        }
        String filterToString = SecurityString.filterToString(StringUtils.trim(pageSize));
        if(StringUtils.isBlank(filterToString))
        {
            CodeCCUtils.infoLog(LOG,"SecurityString filterToString pageSize is blank, illegal param!");
            return defaltPageSize;
        }
        try
        {
            int pageInt = Integer.parseInt(filterToString);
            if(pageInt < 1 || pageInt > 1000)
            {
                CodeCCUtils.infoLog(LOG,"the pageSize is " + pageInt + ", illegal param!");
                return defaltPageSize;
            }
            return pageInt;
        }
        catch (NumberFormatException e)
        {
            CodeCCUtils.errorLog(LOG,"the pageSize parseInt failed, illegal param!", e);
        }
        return defaltPageSize;
    }
    
    
    /**
     * <对当前页参数进行合法校验,默认当前页为1>
     * 
     * @param currentPage   正整数(包含0),默认为1
     * @param defaultValue  正整数(包含0)
     * @return [返回值为正整数,若传参非法,返回默认值1]
     *
     * @author cWX467268
     * @dateTime 2017年11月3日 上午11:03:39
     */
    public static int checkCurrentPage(String currentPage ,int defaultValue)
    {
        int defaltCurrentPage = 1;
        if(defaultValue >= 0)
        {
            defaltCurrentPage = defaultValue;
        }
        else
        {
            CodeCCUtils.infoLog(LOG,"the defaultValue is " + defaultValue + ", illegal param!");
        }
        
        if(StringUtils.isBlank(currentPage))
        {
            CodeCCUtils.infoLog(LOG,"the currentPage is blank, illegal param!");
            return defaltCurrentPage;
        }
        String filterToString = SecurityString.filterToString(StringUtils.trim(currentPage));
        if(StringUtils.isBlank(filterToString))
        {
            CodeCCUtils.infoLog(LOG,"SecurityString filterToString currentPage is blank, illegal param!");
            return defaltCurrentPage;
        }
        try
        {
            int pageInt = Integer.parseInt(filterToString);
            if(pageInt >= 0)
            {
                return pageInt;
            }
            else
            {
                CodeCCUtils.infoLog(LOG,"the currentPage is " + pageInt + ", illegal param!");
            }
            return defaltCurrentPage;
        }
        catch (NumberFormatException e)
        {
            CodeCCUtils.errorLog(LOG,"the currentPage parseInt failed , illegal param!", e);
        }
        return defaltCurrentPage;
    }
}
