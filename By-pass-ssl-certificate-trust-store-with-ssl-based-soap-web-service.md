http://www.ioncannon.net/programming/1280/using-a-http-proxy-to-debug-jax-ws-and-soap-over-https/
https://www.mkyong.com/webservices/jax-ws/how-to-bypass-certificate-checking-in-a-java-web-service-client/


//Java code...............

		// The following tells Java to ignore certificate problems
		TrustManager[] trustAllCerts = new TrustManager[]
		{
		  new X509TrustManager()
		  {
		    public java.security.cert.X509Certificate[] getAcceptedIssuers()
		    {
		      return null;
		    }
		 
		    public void checkClientTrusted(java.security.cert.X509Certificate[] certs, String authType)
		    {
		    }
		 
		    public void checkServerTrusted(java.security.cert.X509Certificate[] certs, String authType)
		    {
		    }
		  }
		};
		 
		try
		{
		  SSLContext context = SSLContext.getInstance("TLS");
		  context.init(null, trustAllCerts, new java.security.SecureRandom());
		  HttpsURLConnection.setDefaultSSLSocketFactory(context.getSocketFactory());
		}
		catch (Exception e)
		{
			e.printStackTrace();
		}
		 
		// This tells Java to not worry about hostnames matching
		HttpsURLConnection.setDefaultHostnameVerifier(new HostnameVerifier()
		{
		  public boolean verify(String string, SSLSession ssls)
		  {
		    return true;
		  }
		});