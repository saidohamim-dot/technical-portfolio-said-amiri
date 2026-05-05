import java.util.Scanner;
public class GradeTracker {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int count;
        do {
            System.out.print("Enter number of students to process between 1 and 10: ");
            count = scanner.nextInt();
        } while (count < 1 || count > 10);
        int[] scores = new int[count];
        for (int i = 0; i < count; i++) {
            int score;
            do {
                System.out.print("Enter the score for Student " + (i + 1) + ": ");
                score = scanner.nextInt();
            } while (score < 0 || score > 100);
            scores[i] = score;
        }
        System.out.println();
        printReport(scores, count);
        scanner.close();
    }
    static char getLetterGrade(int score) {
        if (score >= 90) {
            return 'A';
        } else if (score >= 80) {
            return 'B';
        } else if (score >= 70) {
            return 'C';
        } else if (score >= 60) {
            return 'D';
        } else {
            return 'F';
        }
    }
    static double computeAverage(int total, int count) {
        return (double) total / count;
    }
    static void printReport(int[] scores, int count) {
        int total = 0;
        int highest = scores[0];
        int lowest = scores[0];
        int passingStudents = 0;
        System.out.println("========================================");
        System.out.println("    CS 234 - STUDENT GRADE TRACKER");
        System.out.println("========================================");
        System.out.printf("%-12s %-8s %-8s %-8s%n", "Student", "Score", "Grade", "Status");
        System.out.println("----------------------------------------");
        for (int i = 0; i < count; i++) {
            int score = scores[i];
            char grade = getLetterGrade(score);
            String status;
            if(grade!='F'){
                status="PASS";
            } else {
                status="FAIL";
            }
            total = total+score;
            if (score > highest) {
                highest = score;
            }
            if (score < lowest) {
                lowest = score;
            }
            if (grade != 'F') {
                passingStudents++;
            }
            System.out.printf("Student %-4d %-8d %-8c %-8s%n", (i + 1), score, grade, status);
        }
        System.out.println("========================================");
        double average = computeAverage(total, count);
        System.out.printf("Class average: %.2f%n",average);
        System.out.printf("Highest Score: %d%n",highest);
        System.out.printf("Lowest Score:  %d%n",lowest);
        System.out.printf("Students Passing: %d / %d%n",passingStudents,count);
        System.out.println("========================================");
    }
}
