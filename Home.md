import java.security.Provider;
import java.security.Security;
import java.security.*;


public class SecurityListings {

    public static void main(String[] args) {

        for (Provider provider : Security.getProviders()) {
            System.out.println("Provider: " + provider.getName());
            for (Provider.Service service : provider.getServices()) {
                System.out.println("  Algorithm: " + service.getAlgorithm());
            }
        }
		
	/*Key key = SecretKeyFactory.getInstance("MD5").generateSecret(new PBEKeySpec(password.toCharArray()));
		cipher = Cipher.getInstance("MD5");  
		cipher.init(Cipher.ENCRYPT_MODE, key);  
		byte[] encrypted = cipher.doFinal("ksksksksksalalalalalal");
		
		System.out.println(encrypted);*/
    }
}
