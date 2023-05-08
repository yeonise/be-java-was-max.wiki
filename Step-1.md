## Class WebServer

``` java
public class WebServer {
    private static final Logger LOGGER = LoggerFactory.getLogger(WebServer.class);
    private static final int DEFAULT_PORT = 8080; // 기본 포트 값 설정

    public static void main(String[] args) throws Exception {
        int port = 0; // port 0으로 초기화
        if (args == null || args.length == 0) { // 인자가 없는 경우
            port = DEFAULT_PORT; // DEFAULT_PORT 상수 값을 port에 대입
        } else { // 인자가 하나 이상 있는 경우
            port = Integer.parseInt(args[0]); // args[0]에 저장된 값을 Integer.parseInt() 메서드를 이용하여 정수형으로 변환한 뒤 port 변수에 대입
        }

        // 서버 소켓을 생성
        // 웹 서버는 기본적으로 8080 포트를 사용
        try (ServerSocket listenSocket = new ServerSocket(port)) {
            LOGGER.info("Web Application Server started {} port.", port);

            // 클라이언트와 연결될 때까지 대기
            Socket connection;
            while ((connection = listenSocket.accept()) != null) { // accept() 메서드를 이용하여 클라이언트의 연결 요청을 대기하다가 연결 요청이 들어오면 연결을 수락하고 클라이언트와 통신할 소켓인 connection 객체를 생성
                // accept() 메서드를 호출하는 부분에서 Blocking 상태가 되며 클라이언트의 연결 요청이 들어오기 전까지 대기
                Thread thread = new Thread(new RequestHandler(connection)); // connection 객체를 이용하여 새로운 RequestHandler 객체를 생성한 뒤 새로운 스레드에게 할당
                thread.start();
            }
        }
    }
}
```

<br/>

### `java.net.Socket`

**TCP/IP** 프로토콜을 사용하여 **네트워크 연결을 생성**하는 데 사용한다. 

- 클라이언트 소켓 (Client Socket): 서버에 연결되어 데이터를 보낼 수 있다.
- 서버 소켓 (Server Socket): 클라이언트 연결 요청을 수신하고 클라이언트와 통신할 수 있는 소켓을 생성한다.

**주요 메서드**

- Socket(String host, int port): 지정된 호스트 및 포트 번호로 소켓을 생성
- InputStream getInputStream(): 소켓으로부터 데이터를 읽는 데 사용
- OutputStream getOutputStream(): 소켓으로 데이터를 쓰는 데 사용
- void close(): 소켓 닫기
- InetAddress getInetAddress(): 소켓에 연결된 원격 호스트의 IP 주소를 반환
- int getPort(): 소켓에 연결된 원격 호스트의 포트 번호를 반환

<br/>

### Tomcat Code 참고 자료

[Tomcat에서 Command Line Arguments인 String[] args에서 설정과 관련된 인수들을 처리하는 부분](https://github.com/apache/tomcat/blob/main/java/org/apache/catalina/startup/Catalina.java#L319)

``` java
    /**
     * Process the specified command line arguments.
     *
     * @param args Command line arguments to process
     * @return <code>true</code> if we should continue processing
     */
    protected boolean arguments(String args[]) {

        boolean isConfig = false;
        boolean isGenerateCode = false;

        if (args.length < 1) {
            usage();
            return false;
        }

        for (String arg : args) {
            if (isConfig) {
                configFile = arg;
                isConfig = false;
            } else if (arg.equals("-config")) {
                isConfig = true;
            } else if (arg.equals("-generateCode")) {
                setGenerateCode(true);
                isGenerateCode = true;
            } else if (arg.equals("-useGeneratedCode")) {
                setUseGeneratedCode(true);
                isGenerateCode = false;
            } else if (arg.equals("-nonaming")) {
                setUseNaming(false);
                isGenerateCode = false;
            } else if (arg.equals("-help")) {
                usage();
                return false;
            } else if (arg.equals("start")) {
                isGenerateCode = false;
                // NOOP
            } else if (arg.equals("configtest")) {
                isGenerateCode = false;
                // NOOP
            } else if (arg.equals("stop")) {
                isGenerateCode = false;
                // NOOP
            } else if (isGenerateCode) {
                generatedCodeLocationParameter = arg;
                isGenerateCode = false;
            } else {
                usage();
                return false;
            }
        }

        return true;
    }
```

<br/>

[Tomcat의 BootStrap 클래스의 Main](https://github.com/apache/tomcat/blob/main/java/org/apache/catalina/startup/Bootstrap.java#L431)

``` java
    /**
     * Main method and entry point when starting Tomcat via the provided
     * scripts.
     *
     * @param args Command line arguments to be processed
     */
    public static void main(String args[]) {

        synchronized (daemonLock) {
            if (daemon == null) {
                // Don't set daemon until init() has completed
                Bootstrap bootstrap = new Bootstrap();
                try {
                    bootstrap.init();
                } catch (Throwable t) {
                    handleThrowable(t);
                    t.printStackTrace();
                    return;
                }
                daemon = bootstrap;
            } else {
                // When running as a service the call to stop will be on a new
                // thread so make sure the correct class loader is used to
                // prevent a range of class not found exceptions.
                Thread.currentThread().setContextClassLoader(daemon.catalinaLoader);
            }
        }

        try {
            String command = "start";
            if (args.length > 0) {
                command = args[args.length - 1];
            }

            if (command.equals("startd")) {
                args[args.length - 1] = "start";
                daemon.load(args);
                daemon.start();
            } else if (command.equals("stopd")) {
                args[args.length - 1] = "stop";
                daemon.stop();
            } else if (command.equals("start")) {
                daemon.setAwait(true);
                daemon.load(args);
                daemon.start();
                if (null == daemon.getServer()) {
                    System.exit(1);
                }
            } else if (command.equals("stop")) {
                daemon.stopServer(args);
            } else if (command.equals("configtest")) {
                daemon.load(args);
                if (null == daemon.getServer()) {
                    System.exit(1);
                }
                System.exit(0);
            } else {
                log.warn("Bootstrap: command \"" + command + "\" does not exist.");
            }
        } catch (Throwable t) {
            // Unwrap the Exception for clearer error reporting
            if (t instanceof InvocationTargetException &&
                    t.getCause() != null) {
                t = t.getCause();
            }
            handleThrowable(t);
            t.printStackTrace();
            System.exit(1);
        }
    }
```

<br/>

## Class RequestHandler

``` java
public class RequestHandler implements Runnable {
    private static final Logger LOGGER = LoggerFactory.getLogger(RequestHandler.class);

    private Socket connection;

    public RequestHandler(Socket connectionSocket) {
        this.connection = connectionSocket;
    }

    public void run() {
        LOGGER.debug("New Client Connect! Connected IP : {}, Port : {}", connection.getInetAddress(),
                connection.getPort());

        try (InputStream in = connection.getInputStream(); OutputStream out = connection.getOutputStream()) {
            // TODO 사용자 요청 처리 구현
            DataOutputStream dos = new DataOutputStream(out);
            byte[] body = "Hello World".getBytes();
            response200Header(dos, body.length);
            responseBody(dos, body);
        } catch (IOException e) {
            LOGGER.error(e.getMessage());
        }
    }

    private void response200Header(DataOutputStream dos, int lengthOfBodyContent) {
        try {
            dos.writeBytes("HTTP/1.1 200 OK\r\n");
            dos.writeBytes("Content-Type: text/html;charset=utf-8\r\n");
            dos.writeBytes("Content-Length: " + lengthOfBodyContent + "\r\n");
            dos.writeBytes("\r\n");
        } catch (IOException e) {
            LOGGER.error(e.getMessage());
        }
    }

    private void responseBody(DataOutputStream dos, byte[] body) {
        try {
            dos.write(body, 0, body.length);
            dos.flush();
        } catch (IOException e) {
            LOGGER.error(e.getMessage());
        }
    }
}
```

<br/>

- **DataOutputStream** : 바이트 기반의 출력 스트림 클래스. 자바의 기본 자료형 데이터를 출력 스트림으로 보내기 위해 사용한다.  
`writeInt`, `writeLong`, `writeDouble` 등의 메서드를 이용하여 `int`, `long`, `double` 등의 기본 자료형 데이터를 출력할 수 있다.
- **InputStream** : 바이트 기반의 입력 스트림 클래스. `read()` 메서드를 이용하여 1바이트씩 데이터를 읽을 수 있다.
- **OutputStream** : 바이트 기반의 출력 스트림 클래스. `write()` 메서드를 이용하여 1바이트씩 데이터를 출력할 수 있다.
