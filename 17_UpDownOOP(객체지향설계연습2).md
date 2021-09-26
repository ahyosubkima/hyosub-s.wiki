# 메인클래스

```java

public class UpDownMain {
public static void main(String[] args) {
	
//필요한 객체들 생성, 메소드 사용.	

	//player
	//enemy
	//judge
	
	Player p = new Player();
	Enemy  e = new Enemy();
	Judge j = new Judge();
	
	j.play(e, p);
	
}
}

```

## judge 클래스

```java

public class Judge {

	public void play(Enemy e, Player p) {
		// e가 랜덤숫자를 뽑는 걸로 시작
		int comNum = e.ChooseNum();
		System.out.println(comNum); // 개발자 테스트용(랜덤숫자확인)

		int playerNum = 0; // 반복문을 위한 초기화
		boolean isOver = false;

		for (int turn = 1; true; turn++) { //while문 대체가능
			System.out.println("뭐 : ");
			playerNum = p.say(); 

			isOver = result(comNum, playerNum, turn);
			if (isOver == true) {
				break;
			}
		}
	}

	private boolean result(int comNum, int playerNum, int turn) {
		if (comNum == playerNum) {
			System.out.printf("Correct! you tried %d times!", turn);
			return true;
		} else if (comNum < playerNum) {
			System.out.println("Down");
		} else {
			System.out.println("Up");
		}
		return false;
	}

}

```

## enemy 클래스

```java
import java.util.Random;

public class Enemy extends Random {

	public int ChooseNum() {
		return super.nextInt(99) + 1; // 1~100까지

	}

}

```

### player 클래스

```java
import java.util.Scanner;

public class Player {

	Scanner k;

	public Player() {
		k = new Scanner(System.in);

	}

	public int say() {
		// TODO Auto-generated method stub
		return k.nextInt();
	}

}
```