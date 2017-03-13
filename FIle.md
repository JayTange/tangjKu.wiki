import java.io.BufferedReader;
import java.io.File;
import java.io.FileInputStream;
import java.io.FileNotFoundException;
import java.io.FileOutputStream;

import java.io.IOException;
import java.io.InputStreamReader;
import java.util.ArrayList;

import org.apache.commons.codec.binary.Base64;
import org.apache.commons.codec.binary.Hex;






public class FileUtils {

	public static void writeToFile(String path, String content) {
		try {
			FileOutputStream fos = new FileOutputStream(path);
			// 判断内容是否为空
			if (content.equals("")) {
				System.out.println("请输入内容");
			} else {
				// 写入文件
				fos.write(content.getBytes("GBK"));
				fos.close();
				System.out.println("写入成功");
			}
		} catch (FileNotFoundException e) {
			e.printStackTrace();
			System.out.println("文件未找到啊");
		} catch (IOException e) {
			e.printStackTrace();
			System.out.println("内容输入有误");
		}
	}
	
	/**
	 * 将内容写入文件HEX
	 * 
	 * @param path
	 * @param content
	 */
	
	public static void writeToFileHex(String path, byte[] content) {
		try {
			FileOutputStream fos = new FileOutputStream(new File(path));
			// 判断内容是否为空
			if (content.equals("")) {
				System.out.println("文件内容为空");
			} else {
				// 写入文件
				fos.write(Hex.encodeHexString(content).getBytes());
				fos.close();
				System.out.println("写入成功");
			}
		} catch (FileNotFoundException e) {
			e.printStackTrace();
			System.out.println("文件未找到啊");
		} catch (IOException e) {
			e.printStackTrace();
			System.out.println("内容输入有误");
		}
	}
	/**
	 * 写入文件 byte[]形式
	 * @param path
	 * @param content
	 */
	public static void writeToFileRaw(String path, byte[] content) {
		try {
			FileOutputStream fos = new FileOutputStream(new File(path));
			// 判断内容是否为空
			if (content.equals("")) {
				System.out.println("请输入内容");
			} else {
				// 写入文件
				fos.write(content);
				fos.close();
				System.out.println("写入成功");
			}
		} catch (FileNotFoundException e) {
			e.printStackTrace();
			System.out.println("文件未找到啊");
		} catch (IOException e) {
			e.printStackTrace();
			System.out.println("内容输入有误");
		}
	}
	/**
	 * 写入文件base形式
	 * @param path
	 * @param content
	 */
	public static void writeToFileB64(String path, byte[] content) {
		try {
			FileOutputStream fos = new FileOutputStream(new File(path));
			// 判断内容是否为空
			if (content.equals("")) {
				System.out.println("请输入内容");
			} else {
				// 写入文件
				fos.write(Base64.encodeBase64String(content).getBytes());
				fos.close();
				System.out.println("写入成功");
			}
		} catch (FileNotFoundException e) {
			e.printStackTrace();
			System.out.println("文件未找到啊");
		} catch (IOException e) {
			e.printStackTrace();
			System.out.println("内容输入有误");
		}
	}

	/**
	 * 定义指定的路径，并从中读取字符串
	 * 
	 * @param path
	 * @return
	 */
	public static String readFileToString(String path) {
		StringBuffer result = new StringBuffer();
		try {
			FileInputStream fis = new FileInputStream(path);
			// 生成1024长度的数组
			byte[] bbuf = new byte[1024];
			// 读取文件指示器
			int hasRead = 0;
			// 读取文件内容，hasread为1024等于bbuf.length
			while ((hasRead = fis.read(bbuf)) > 0) {
				// 添加一个其实位置为0，长度为hasread的字节数组，再去除空格
				result.append(new String(bbuf, 0, hasRead).trim());
			}
			fis.close();
		} catch (FileNotFoundException e) {
			e.printStackTrace();
		} catch (IOException e) {
			e.printStackTrace();
		}
		return result.toString();
	}
	
	public static String readBigFileToString(String path) {
		StringBuffer result = new StringBuffer();
		try {
			FileInputStream fis = new FileInputStream(path);
			// 生成1024长度的数组
			byte[] bbuf = new byte[1024];
			// 读取文件指示器
			int hasRead = 0;
			// 读取文件内容，hasread为1024等于bbuf.length
			while ((hasRead = fis.read(bbuf)) > 0) {
				// 添加一个其实位置为0，长度为hasread的字节数组，再去除空格
				result.append(new String(bbuf, 0, hasRead).trim());
				System.out.println(result.toString());
			}
			fis.close();
		} catch (FileNotFoundException e) {
			e.printStackTrace();
		} catch (IOException e) {
			e.printStackTrace();
		}
		return result.toString();
	}
	
	
	/**
	 * 从文件中读取 二进制字符串
	 * @param filePath
	 * @return
	 * @throws IOException
	 */
	 public static byte[] getFileRaw(String filePath) throws IOException{
		 File file = new File(filePath);
		 FileInputStream fis = new FileInputStream(file);
		 ArrayList<Byte> re = new ArrayList<Byte>();
		 
		 int r;
		 while((r=fis.read())!=-1){
			 re.add((byte) r);
		 }
		 fis.close();
		 
		 byte[] re2 = new byte[re.size()];
		 for(int i=0;i<re.size();i++){
			 re2[i] = re.get(i);
		 }
		 return re2;
	 }
	 /**
	  * 从文件中读取base64编码的字符串
	  * @param filePath
	  * @return
	  * @throws IOException
	  */
	 public static byte[] getFileBase64(String filePath) throws IOException{
		 File file = new File(filePath);
		 StringBuilder result = new StringBuilder();
		 if(file.isFile() && file.exists()){
			 InputStreamReader read = new InputStreamReader(new FileInputStream(file));
			 BufferedReader bufferedReader = new BufferedReader(read);
			 String s = null;
			 int i = 0;
			 while((s = bufferedReader.readLine())!=null){
				 if(i>0){
					 result.append(System.lineSeparator());
					 result.append(s);
					 i++;
				 }
			 }
			 bufferedReader.close();
		 }
		 String re = new String(result);
		 return Base64.decodeBase64(re);
	 }
	 /**
	  * 从文件中读取16进制
	  * @param filePath
	  * @return
	  * @throws IOException
	  */
	 public static String getFileHex(String textfile) throws IOException {
	        File file = new File(textfile);
	        StringBuilder result = new StringBuilder();
	        if (file.isFile() && file.exists()) {
	            InputStreamReader read = new InputStreamReader(new FileInputStream(file));
	            BufferedReader bufferedReader = new BufferedReader(read);
	            String s = null;
	            int i = 0;
	            while ((s = bufferedReader.readLine()) != null) {//使用readLine方法，一次读一行
	                if (i > 0)
	                    result.append(System.lineSeparator());
	                result.append(s);
	                i++;
	            }
	            bufferedReader.close();
	        }

	        return new String(result);
	    }