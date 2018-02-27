package com.huawei.netcare.lib.util;

import java.io.File;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;
import java.util.zip.ZipOutputStream;

import org.apache.commons.io.FileUtils;
import org.apache.commons.io.IOUtils;
import org.apache.tools.zip.ZipEntry;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

/**
 * 文件压缩的工具类

 */
public class FileCompressUtil
{
    
    private static final Logger LOG = LoggerFactory.getLogger(FileCompressUtil.class);
    
    /**
    * 压缩文件夹
    * @param inputFilePath
    * @param zipFileName
    */
    public String fileCompress(String inputFilePath, String zipFileName)
    {
        //如果自定义压缩名为空则默认文件名字
        if (StringUtil.isBlankStr(zipFileName)){
            zipFileName = new File(inputFilePath).getPath() + ".zip";
        }
        zip(zipFileName, new File(inputFilePath));
        
        return zipFileName;
    }
    
    private static void zip(String zipFileName, File inputFile)
    {
        ZipOutputStream out = null;
        FileOutputStream openOutputStream = null;
        try
        {
            //fortify修改
            openOutputStream = FileUtils.openOutputStream(FileUtils.getFile(zipFileName));
            out = new ZipOutputStream(openOutputStream);
            zip(out, inputFile, "");
            CodeCCUtils.infoLog(LOG, "File compress done!");
        }
        catch (Exception e)
        {
            CodeCCUtils.errorLog(LOG, "zip excute error", e);
        }
        finally
        {
            IOUtils.closeQuietly(out);
            IOUtils.closeQuietly(openOutputStream);
        }
        
    }
    
    private static void zip(ZipOutputStream out, File f, String base)
    {
        if (f.isDirectory())
        {
            File[] fl = f.listFiles();
            try
            {
                out.putNextEntry(new ZipEntry(base + "/"));
            }
            catch (IOException e)
            {
                CodeCCUtils.errorLog(LOG, "putNextEntry excute error", e);
            }
            base = base.length() == 0 ? "" : base + "/";
            if (fl != null)
            {
                for (int i = 0; i < fl.length; i++)
                {
                    zip(out, fl[i], base + fl[i].getName());
                }
            }
        }
        else
        {
            FileInputStream in = null;
            try
            {
                out.putNextEntry(new ZipEntry(base));
                in = new FileInputStream(f);
                int b;
                while ((b = in.read()) != -1)
                {
                    out.write(b);
                }
                
            }
            catch (IOException e)
            {
                CodeCCUtils.errorLog(LOG, "zip excute error", e);
            }
            finally
            {
                IOUtils.closeQuietly(in);
            }
            
        }
    }
}
