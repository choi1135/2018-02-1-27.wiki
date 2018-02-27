package com.huawei.netcare.lite.common.util;

import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpSession;

import org.apache.commons.lang.ObjectUtils;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import com.huawei.netcare.lib.basic.util.HttpUtilEx;
import com.huawei.netcare.lib.util.CodeCCUtils;
import com.huawei.netcare.pub.log.manager.LogManager;

/**
 * 
 * <一句话功能简述>
 * <功能详细描述>
 * 
 */
public class OperationLogUtil
{
    
    private static final Logger LOG = LoggerFactory
            .getLogger(OperationLogUtil.class);
    
    private static final ExecutorService cachedThreadPool = Executors
            .newCachedThreadPool();
    
    /**
     * 
     * @param request
     * @param operResult : 操作结果,Constant.SUCCESS,Constant.FAIL
     * @param productFamily : 产品线或者平台:Constant.operObj,Constant.wireless,Constant.epc，，，等,视具体情况从后台代码获取
     * @param projectClass : 操作类型,如,项目类：Constant.PROJECTCLASS,项目类:Constant.TASKCLASS,安全事件Constant.SECURITY_INCIDENTS等
     * @param operatName : 操作名,如：删除任务:Constant.DELETETASK，删除项目:Constant.DELETEPROJECT等
     * @param descript : 详细描述，操作名称+操作对象名称，如删除项目：Constant.DELETEPROJECT + " " + 所删项目名称
     * 
     * 方法调用事例：OperationLogUtil.outPutLog(request, operResult, project.getProduct(), Constant.RISKPROJECTCLASS, Constant.CREATERISKPROJECT,Constant.CREATERISKPROJECT + " "+ projectName);
     */
    public static void outPutLog(final HttpServletRequest request1,
        String operResult, String productFamily, String projectClass,
        String operatName, String descript)
    {
        try
        {
            String userName = getUserName(request1);
            String userType = getUserType(request1);
            outPutLog(request1,
                    operResult,
                    productFamily,
                    projectClass,
                    operatName,
                    descript,
                    userName,
                    userType);
            
        }
        catch (Exception e)
        {
            CodeCCUtils.errorLog(LOG, "outPutLog failure", e);
        }
        
    }
    
    public static void outPutLog(final HttpServletRequest request1,
        String operResult, String productFamily, String projectClass,
        String operatName, String descript, String userName, String userType)
    {
        try
        {
            String ip = HttpUtilEx.getClientHost(request1);
            cachedThreadPool.execute(new Runnable()
            {
                @Override
                public void run()
                {
                    LogManager.inserLogInfo(userName,
                            userType,
                            projectClass,
                            productFamily,
                            operResult,
                            descript,
                            ip,
                            operatName);
                }
            });
            
        }
        catch (Exception e)
        {
            CodeCCUtils.errorLog(LOG, "outPutLog failure", e);
        }
        
    }
    
    private static String getUserName(HttpServletRequest request)
    {
        HttpSession session = request.getSession();
        String userName = ObjectUtils
                .toString(session.getAttribute("userName"));
        return userName;
    }
    
    private static String getUserType(HttpServletRequest request)
    {
        HttpSession session = request.getSession();
        String userType = ObjectUtils
                .toString(session.getAttribute("userType"));
        return userType;
    }
    
}
