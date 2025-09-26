# Rayyan_Bankaccount_assignment
#java assignment
import java.util.Scanner;

public class Bank {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        double balance = (double)0.0F;
        System.out.print("Enter Account Number: ");
        String accountNumber = sc.nextLine();
        System.out.print("Enter Account Holder Name: ");
        String accountHolder = sc.nextLine();
        System.out.print("Enter Initial Balance: ");
        balance = sc.nextDouble();

        int choice;
        do {
            System.out.println("\n--- Simple Bank Menu ---");
            System.out.println("1. Deposit");
            System.out.println("2. Withdraw");
            System.out.println("3. Show Account Info");
            System.out.println("4. Exit");
            System.out.print("Enter choice: ");
            choice = sc.nextInt();
            if (choice == 1) {
                System.out.print("Enter amount to deposit: ");
                double amount = sc.nextDouble();
                if (amount > (double)0.0F) {
                    balance += amount;
                    System.out.println("Deposited: ₹" + amount);
                } else {
                    System.out.println("Deposit amount must be greater than 0.");
                }
            } else if (choice == 2) {
                System.out.print("Enter amount to withdraw: ");
                double amount = sc.nextDouble();
                if (amount > (double)0.0F && amount <= balance) {
                    balance -= amount;
                    System.out.println("Withdrawn: ₹" + amount);
                } else {
                    System.out.println("Not enough balance or invalid amount!");
                }
            } else if (choice == 3) {
                System.out.println("\n--- Account Info ---");
                System.out.println("Account Number: " + accountNumber);
                System.out.println("Account Holder: " + accountHolder);
                System.out.println("Balance: ₹" + balance);
            } else if (choice == 4) {
                System.out.println("Exiting... Thank you!");
            } else {
                System.out.println("Invalid choice. Try again!");
            }
        } while(choice != 4);

        sc.close();
    }
}
