Welcome to the lesson-6-6!
import java.util.Scanner;

public class Praktikum {

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.println("Введите год:");
        int year = scanner.nextInt();

        if (isLeapYear(year)) {

            System.out.println("12.09." + year);
        } else {
            System.out.println("13.09." + year);
        }
    }// здесь нужно вывести результат


    public static boolean isLeapYear(int year) {
        if ((year % 4 == 0 & year % 100 != 0) || year % 400 == 0) {
            return true;
        } else {
            return false;
        }
