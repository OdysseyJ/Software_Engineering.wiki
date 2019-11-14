Software Engineering - CSE4006
------
Singleton Pattern
------
##### professor. 정소희</br>
------

**1. 개요**


* Singleton Pattern에 대해서 이해한다.</br>
  * Singleton Pattern : 인스턴스가 오직 하나만 생성되는 것을 보장하고, 어디에서든 이 인스턴스에 접근할 수 있도록 하는 디자인 패턴


**2. 과제 설명**
* 다음 TicketMaker 클래스는 getNextTicketNumber메소드를 호출할 때마다 1000, 1001, 1002, ... 라는 수를 순서대로 반환하는 것으로 Ticket의 번호나 일련 번호를 생성할 때 사용한다. 현재 TicketMaker 클래스는 인스턴스를 몇 개라도 만들 수 있다. Singleton Pattern을 적용해서 인스턴스가 하나만 만들어지도록 하시오.


**3. 사용언어 / 환경**


* Java / Mac OS

------
### [주어진 소스코드]

<img width="355" alt="스크린샷 2019-11-14 오후 5 18 28" src="https://user-images.githubusercontent.com/23691933/68838886-e4e89c00-0702-11ea-833e-868a3ec1fd06.png">

<img width="478" alt="스크린샷 2019-11-14 오후 5 18 40" src="https://user-images.githubusercontent.com/23691933/68838888-e5813280-0702-11ea-8967-f2a0f1eae309.png">

<img width="405" alt="스크린샷 2019-11-14 오후 5 18 44" src="https://user-images.githubusercontent.com/23691933/68838890-e5813280-0702-11ea-9d13-cfc13da3180b.png">


------
### [주어진 소스코드의 취약점 분석]

 * 현재 주어진 TicketMaker 클래스는 생성자가 public이기 때문에, 여러개의 티켓 메이커 객체를 만들어낼 수 있다. 이렇게 되면 여러 티켓메이커 객체에서 같은 넘버를 가진 티켓들이 만들어지게 되는데, 이는 우리가 의도한 바와 다르다.

```java
public class TicketMaker {
        private int ticket = 1000;

        // TicketMaker(){} 디폴트 생성자가 생략된 상태.
	
	public synchronized static int getNextTicketNumber() {
		return ticket++;
	}
}
```

------
### [취약점 개선 - Singleton Pattern]

 * 우선 먼저, TicketMaker()생성자를 private으로 변경한다.
 * 이후, private한 생성자를 내부 메서드에서 불러 사용하기 위해 getNextTicketNumber()메서드를 static으로 선언한다.
 * 이는 단일 쓰레드 방식에서는 1개의 객체가 보장되지만, 멀티 쓰레드 방식에서는 1개의 객체가 보장되지 않는다
   * 객체를 만드는 도중에 다른 쓰레드가 접근해 새로운 객체를 만들수 있음.
```java
public class TicketMaker {
        public static TicketMaker ticketmaker = null;
	private int ticket = 1000;
	
	// private으로 만든다.
	private TicketMaker() {
	}
	
        // 티켓메이커 객체가 없으면 객체를 생성후 ticketnumber를 준다.
	public static int getNextTicketNumber() {
		if(ticketmaker == null) {
			ticketmaker = new TicketMaker();
		}
		return ticketmaker.ticket++;
	}
}
```

 * 멀티쓰레딩시 싱글톤 패턴을 유지하는 방법



**[early loading]**
```java
public class TicketMaker {
        // static한 객체를 컴파일시 만들어버린다.
        public static TicketMaker ticketmaker = new TicketMaker();
	private int ticket = 1000;
	
	// private으로 만든다.
	private TicketMaker() {
	}
	
        // 티켓메이커 객체가 없으면 객체를 생성후 ticketnumber를 준다.
	public static int getNextTicketNumber() {
		return ticketmaker.ticket++;
	}
}
```

**[lazy loading]**
```java
public class TicketMaker {
	private static TicketMaker ticketmaker = null;
	private int ticket = 1000;
	
	// 쓰레드가 접근하는 순서는 JVM이 운영체제에게 위임해서 운영체제가 결정한다.
	private TicketMaker() {
	}
	
        // synchronized를 통해 여러 쓰레드의 접근을 막는다.
	public synchronized static int getNextTicketNumber() {
		if(ticketmaker == null) {
			ticketmaker = new TicketMaker();
		}
		return ticketmaker.ticket++;
	}
}
```

------
### [전체 소스코드 - early loading] : Static객체를 선언해 컴파일시 객체를 하나만 만드는 기법

**[UserThread.java]** : 
```java
public class UserThread extends Thread {
	public UserThread(String name) {
		super(name);
	}
	
	public void run() {
		System.out.println(Thread.currentThread().getName() + " is making ticket: " + TicketMaker.getNextTicketNumber());
	}
}
```

**[TicketMaker.java]** : 

```java
public class TicketMaker {
	private static TicketMaker ticketmaker = new TicketMaker();
	private int ticket = 1000;
	
	// 쓰레드가 접근하는 순서는 JVM이 운영체제에게 위임해서 운영체제가 결정한다.
	private TicketMaker() {
	}
	
	public static int getNextTicketNumber() {
		return ticketmaker.ticket++;
	}
}
```
TicketMaker() 생성자는 private선언후, static 객체를 만든다.
여러개 쓰레드에서의 동시접속을 막기 위해 synchronized를 이용한다.

**[Client.java]** : 

```java
public class Client {
	public static void main(String[] args) {
		UserThread[] users = new UserThread[10];
		for (int i = 0; i < users.length; i++) {
			users[i] = new UserThread((i+1) + "-thread");
			users[i].start();
		}
	}
}
```

------
### [전체 소스코드 - lazy loading] : synchronized를 이용해 런타임시 여러 쓰레드 접근을 방지한다.

**[UserThread.java]** : 
```java
public class UserThread extends Thread {
	public UserThread(String name) {
		super(name);
	}
	
	public void run() {
		System.out.println(Thread.currentThread().getName() + " is making ticket: " + TicketMaker.getNextTicketNumber());
	}
}
```

**[TicketMaker.java]** : 

```java
public class TicketMaker {
	private static TicketMaker ticketmaker = null;
	private int ticket = 1000;
	
	// 쓰레드가 접근하는 순서는 JVM이 운영체제에게 위임해서 운영체제가 결정한다.
	private TicketMaker() {
	}
	
	public synchronized static int getNextTicketNumber() {
		if(ticketmaker == null) {
			ticketmaker = new TicketMaker();
		}
		return ticketmaker.ticket++;
	}
}
```
TicketMaker() 생성자는 private선언후, 만약 ticketmaker객체가 없으면 하나 만들고
있으면 해당 객체의 티켓을 반환한다. synchronized를 이용해 여러 쓰레드의 접근을 막아 ticket객체가 하나만 생성될 수 있도록 한다.

**[Client.java]** : 

```java
public class Client {
	public static void main(String[] args) {
		UserThread[] users = new UserThread[10];
		for (int i = 0; i < users.length; i++) {
			users[i] = new UserThread((i+1) + "-thread");
			users[i].start();
		}
	}
}
```


------
### [예상되는 클라이언트 실행 결과와 실제 실행 결과]

 * 예상되는 클라이언트 실행 결과

<img width="206" alt="스크린샷 2019-11-14 오후 5 18 48" src="https://user-images.githubusercontent.com/23691933/68838905-eade7d00-0702-11ea-8683-f67ecd669bc0.png"></br>

 * 실제 실행 결과

<img width="243" alt="스크린샷 2019-11-14 오후 5 23 31" src="https://user-images.githubusercontent.com/23691933/68839233-9d164480-0703-11ea-9ba2-fcc55fbcaf0e.png"></br>
