import java.util.Scanner;

public class StudentGradeCalculator {

    public static void main(String[] args) {
       
        Scanner scanner = new Scanner(System.in);
        
        System.out.println("--- Student Grade Calculator ---");
        

        System.out.print("Enter the number of subjects: ");
        int numSubjects = scanner.nextInt();
        
   
        int[] marks = new int[numSubjects];
        int totalMarks = 0;

  
        for (int i = 0; i < numSubjects; i++) {
            System.out.printf("Enter marks for Subject %d (out of 100): ", i + 1);
            int subjectMarks = scanner.nextInt();
            
          
            while (subjectMarks < 0 || subjectMarks > 100) {
                System.out.println("Invalid input. Marks must be between 0 and 100.");
                System.out.printf("Enter marks for Subject %d (out of 100) again: ", i + 1);
                subjectMarks = scanner.nextInt();
            }
            
            marks[i] = subjectMarks;
          
            totalMarks += subjectMarks;
        }
        

        scanner.close();


        double averagePercentage = (double) totalMarks / numSubjects;


        char grade = calculateGrade(averagePercentage);


        displayResults(totalMarks, averagePercentage, grade, numSubjects);
    }
    
  
    public static char calculateGrade(double averagePercentage) {
        if (averagePercentage >= 90) {
            return 'A';
        } else if (averagePercentage >= 80) {
            return 'B';
        } else if (averagePercentage >= 70) {
            return 'C';
        } else if (averagePercentage >= 60) {
            return 'D';
        } else {
            return 'F'; 
        }
    }

    public static void displayResults(int totalMarks, double averagePercentage, char grade, int numSubjects) {
        System.out.println("\n--- Results ---");
        System.out.println("Total Subjects: " + numSubjects);
        System.out.println("Total Marks (Maximum possible: " + (numSubjects * 100) + "): " + totalMarks);
        System.out.printf("Average Percentage: %.2f%%\n", averagePercentage);
        System.out.println("Grade Assigned: " + grade);
        System.out.println("-----------------");
    }
}# codsoft2
