import java.io.IOException;
import java.security.SecureRandom;


import exercise4.utils.FileUtils;

import javax.crypto.Cipher;
import javax.crypto.KeyGenerator;
import javax.crypto.SecretKey;
import javax.crypto.spec.IvParameterSpec;
import javax.crypto.spec.SecretKeySpec;

import org.apache.commons.codec.binary.Hex;

public class AES {
	
	private static final String IV_STRING = "16-Bytes--String";
	private static String path1 = "E:/test/1.txt";
	private static String path2 = "E:/test/2.txt";
	private static String path3 = "E:/test/3.txt";
	private static String password = "123456789";
	public static void main(String args[]) throws IOException {
		//path1存放要加密的东西
		byte[] src1 = FileUtils.getFileRaw(path1);
		//加密内容
		byte[] encrypt1 = encrypt(src1, password);
		//写入到path2中
		//FileUtils.writeToFileB64(path2, encrypt1);
		FileUtils.writeToFileHex(path2, encrypt1);
		String src2 = FileUtils.getFileHex(path2);
		System.out.println(src2);
		byte[] decrypt1 = decrypt(src2.getBytes(), password);
		FileUtils.writeToFileHex(path3, decrypt1);
	}

	/**
	 * AES加密JDK版本
	 * 
	 * @param content
	 * @param password
	 * @return
	 */
	public static byte[] encrypt(byte[] content, String password) {
		try {
			KeyGenerator kgen = KeyGenerator.getInstance("AES");
			// 初始化kgen,并生成安全随机数
			 SecureRandom s = SecureRandom.getInstance("SHA1PRNG");
	            s.setSeed(password.getBytes());
	            kgen.init(128, s);
	            SecretKey secretKey = kgen.generateKey();
	            byte[] enCodeFormat = secretKey.getEncoded();
	            SecretKeySpec key = new SecretKeySpec(enCodeFormat, "AES");
	            byte[] initParam = IV_STRING.getBytes();
	            IvParameterSpec ivParameterSpec = new IvParameterSpec(initParam);

	            Cipher cipher = Cipher.getInstance("AES/CBC/PKCS5Padding");
	            cipher.init(Cipher.ENCRYPT_MODE, key, ivParameterSpec);
	            byte[] result = cipher.doFinal(content);
			return result;
		} catch (Exception e) {
			e.printStackTrace();
		}
		return null;
	}

	/**
	 * AES加密JDK版本
	 * 
	 * @param content
	 * @param password
	 * @return
	 */
	public static byte[] decrypt(byte[] content, String password) {
		try {
			KeyGenerator kgen = KeyGenerator.getInstance("AES");
            //kgen.init(128, new SecureRandom(password.getBytes()));
            SecureRandom s = SecureRandom.getInstance("SHA1PRNG");
            s.setSeed(password.getBytes());
            kgen.init(128, s);

            SecretKey secretKey = kgen.generateKey();
            byte[] enCodeFormat = secretKey.getEncoded();
            SecretKeySpec key = new SecretKeySpec(enCodeFormat, "AES");
            Cipher cipher = Cipher.getInstance("AES/CBC/PKCS5Padding");// 创建密码器
            byte[] initParam = IV_STRING.getBytes();
            IvParameterSpec ivParameterSpec = new IvParameterSpec(initParam);
            cipher.init(Cipher.DECRYPT_MODE, key, ivParameterSpec);
            byte[] result = cipher.doFinal(content);
            return result; // 加密
		} catch (Exception e) {
			e.printStackTrace();
		}
		return null;
	}
}










