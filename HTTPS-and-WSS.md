Here is what you would do:

```java
package tests;

import com.paulhammant.tiny.Tiny;
import com.sun.net.httpserver.HttpServer;
import com.sun.net.httpserver.HttpsConfigurator;
import com.sun.net.httpserver.HttpsServer;
import javax.net.ssl.*;
import java.io.FileInputStream;
import java.io.IOException;
import java.net.InetAddress;
import java.net.ServerSocket;
import java.security.*;
import java.security.cert.CertificateException;
import java.util.concurrent.Executors;

public class SecureWebServer extends Tiny.WebServer {

    private SSLContext sslContext;

    {
        char[] passphrase = "changeit".toCharArray();

        try {
            // Load the keystore
            KeyStore ks = KeyStore.getInstance("JKS");
            ks.load(new FileInputStream("keystore.jks"), passphrase);

            // Set up the key manager factory
            KeyManagerFactory kmf = KeyManagerFactory.getInstance("SunX509");
            kmf.init(ks, passphrase);

            // Set up the trust manager factory
            TrustManagerFactory tmf = TrustManagerFactory.getInstance("SunX509");
            tmf.init(ks);

            // Set up the SSL context
            sslContext = SSLContext.getInstance("TLS");
            sslContext.init(kmf.getKeyManagers(), tmf.getTrustManagers(), null);

        } catch (IOException | KeyManagementException | KeyStoreException | NoSuchAlgorithmException |
                 UnrecoverableKeyException | CertificateException e) {
            throw new Tiny.ServerException("Failed to create HTTPS/WSS server."
                    + (passphrase.equals("changeit") ? " You should have changed the passphrase from " +
                    "changeit to the real passphrase)" : ""), e);
        }

    }

    public SecureWebServer(Tiny.Config config) {
        super(config);
    }

    @Override
    protected HttpServer makeHttpServer() throws IOException {
        HttpsServer httpsServer = HttpsServer.create();
        httpsServer.setHttpsConfigurator(new HttpsConfigurator(sslContext));
        httpsServer.setExecutor(Executors.newVirtualThreadPerTaskExecutor());
        return httpsServer;
    }

    @Override
    protected ServerSocket makeWebSocketServer(int wsPort, int wsBacklog, InetAddress wsBindAddr) throws IOException {
        // Create SSL server socket
        SSLServerSocketFactory ssf = sslContext.getServerSocketFactory();
        SSLServerSocket serverSocket = (SSLServerSocket) ssf.createServerSocket(wsPort, wsBacklog, wsBindAddr);
        serverSocket.setNeedClientAuth(false);
        return serverSocket;
    }
}

```

Or don't make a class that extends extends Tiny.WebServer, just do the normal `new Tiny.WebServer(..) {{ paths/filters/endPoints/webSockets }}` setup with those two overridden methods.