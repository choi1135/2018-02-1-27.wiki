package com.huawei.netcare.lite.common.util;

import java.io.File;
import java.io.FileInputStream;
import java.io.IOException;
import java.io.OutputStream;
import java.net.URLDecoder;

import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import org.apache.commons.io.FileUtils;
import org.owasp.esapi.errors.EncodingException;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import com.huawei.netcare.lib.util.Close;
import com.huawei.netcare.lib.util.CodeCCUtils;
import com.huawei.netcare.lib.util.StringUtil;

/**
 * 
 * <一句话功能简述>
 * <功能详细描述>

 */
public class DownloadUtil
{
    private static final Logger LOG = LoggerFactory.getLogger(DownloadUtil.class);
    
    /**
     * 
     * @param response
     * @param request
     * @param filePath
     * @param fileName
     * @throws IOException
     * @throws EncodingException 
     */
    public static void outputExcel(HttpServletResponse response, HttpServletRequest request, String filePath,
        String fileName) throws IOException, EncodingException
    {
        String headerValue = "attachment;filename=" + URLDecoder.decode((fileName), "UTF-8");
        response.setHeader("content-disposition", StringUtil.canonicalPath(headerValue));
        FileInputStream in = null;
        OutputStream out = null;
        try
        {
            //			in = new FileInputStream(StringUtil.changeToSecurePath(filePath));
            File file = FileUtils.getFile(filePath);
            if (file != null)
            {
                in = FileUtils.openInputStream(file);
                out = response.getOutputStream();
                int len = 0;
                byte[] buffer = new byte[1024];
                while ((len = in.read(buffer)) > 0)
                {
                    out.write(buffer, 0, len);
                }
            }
        }
        catch (IOException e)
        {
            CodeCCUtils.errorLog(LOG, "outputExcel Exception");
        }
        finally
        {
            Close.closeInputStream(in);
            Close.closeOutputStream(out);
        }
    }
}
