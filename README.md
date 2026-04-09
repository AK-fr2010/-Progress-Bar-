# -Progress-Bar-

    import java.util.Scanner;

     public class Main {
      public static void main(String[] args) throws InterruptedException {
        Scanner scanner = new Scanner(System.in);

        int task;

        System.out.println("Hello Traveler , Which Task did you complete ?");
        System.out.print("Killed the Monster (Enter 1 )\n   Farmed Crops    (Enter 2 )\n  Explored Caves   (Enter 3 ) :");
        task = scanner.nextInt();

        if (task == 1) {
            System.out.println("Experience gained : 30 exp points");
            for (int i = 0; i <= 30; i++) {
                Thread.sleep(100);
                System.out.print("█");
            }
        }
        if (task == 2) {
            System.out.println("Experience gained : 10 exp points");
            for (int i = 0; i <= 10; i++) {
                Thread.sleep(100);
                System.out.print("█");
            }
        }
        if (task == 3) {
            System.out.println("Experience gained : 20 exp points");
            for (int i = 0; i <= 20; i++) {
                Thread.sleep(100);
                System.out.print("█");
            }
        }
        scanner.close();
    }
    }
