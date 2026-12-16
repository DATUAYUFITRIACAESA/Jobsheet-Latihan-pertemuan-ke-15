# JOBSHEET LATIHAN

**Student Identity:**
* **Name:** Datu Ayu Fitria Ceasa
* **NIM:** 264107020087
* **Class / Present number:** 1I / 06
### 1.1. Assignment 1: Internet Speed Evaluation for One Custome

Kode Sumber (Java)

``` import java.util.Scanner;

public class InternetAttendanceNo {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        double[] testResults = new double[5];
        int failedCount = 0;

        for (int i = 0; i < 5; i++) {
            System.out.print("Test #" + (i + 1) + " (Mbps): ");
            testResults[i] = sc.nextDouble();
            if (testResults[i] == 0) {
                failedCount++;
            }
        }

        double average = calculateAverage(testResults, failedCount);
        String status = determineStatus(average);

        System.out.println("\n--- Evaluation Result ---");
        System.out.println("Failed tests: " + failedCount);
        System.out.println("Average speed (successful tests): " + average + " Mbps");
        System.out.println("Status: " + status);
        
        sc.close();
    }

    public static double calculateAverage(double[] testResults, int failedCount) {
        double total = 0;
        int successCount = testResults.length - failedCount;

        for (double value : testResults) {
            total += value;
        }

        if (successCount == 0) {
            return 0;
        }
        return total / successCount;
    }

    public static String determineStatus(double average) {
        if (average >= 20) {
            return "ACCEPTABLE";
        } else {
            return "NOT ACCEPTABLE";
        }
    }
}
```

Contoh Output
```
Test #1 (Mbps): 25
Test #2 (Mbps): 0
Test #3 (Mbps): 30
Test #4 (Mbps): 20
Test #5 (Mbps): 0

--- Evaluation Result ---
Failed tests: 2
Average speed (successful tests): 25.0 Mbps
Status: ACCEPTABLE
```

### 1.2. Assignment 2: Work Hours Summary for Several Employees

Deskripsi Program

Program ini merekapitulasi jam kerja beberapa karyawan selama 5 hari kerja menggunakan array 2 dimensi berukuran [jumlahKaryawan][5]. Program memvalidasi input jam kerja (0 hingga 12), mencari jam kerja harian tertinggi per karyawan menggunakan fungsi findMaxHours, menentukan status lembur menggunakan fungsi determineOvertimeStatus, serta menghitung total jam kerja seluruh karyawan tiap harinya dan hari dengan total jam kerja tertinggi.

Kode Sumber (Java)
```
import java.util.Scanner;

public class Employee_AttendanceNo {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.print("Enter number of employees: ");
        int numEmployees = sc.nextInt();
        sc.nextLine(); // Membersihkan newline buffer

        String[] names = new String[numEmployees];
        int[][] workHours = new int[numEmployees][5];

        // Input data karyawan dan jam kerja
        for (int i = 0; i < numEmployees; i++) {
            System.out.print("\nEnter name for employee #" + (i + 1) + ": ");
            names[i] = sc.nextLine();

            for (int day = 0; day < 5; day++) {
                int hours;
                while (true) {
                    System.out.print("  Day " + (day + 1) + " working hours (0-12): ");
                    hours = sc.nextInt();
                    if (hours >= 0 && hours <= 12) {
                        workHours[i][day] = hours;
                        break;
                    } else {
                        System.out.println("Invalid hours, please try again!");
                    }
                }
            }
            sc.nextLine(); // Membersihkan newline buffer
        }

        // Menampilkan ringkasan per karyawan
        System.out.println("\n--- Employee Work Hours Summary ---");
        for (int i = 0; i < numEmployees; i++) {
            int totalHours = 0;
            for (int day = 0; day < 5; day++) {
                totalHours += workHours[i][day];
            }

            int maxHours = findMaxHours(workHours[i]);
            String overtimeStatus = determineOvertimeStatus(totalHours);

            System.out.println(names[i] + " -> Total: " + totalHours + " hrs | Max in a day: " + maxHours + " hrs | Status: " + overtimeStatus);
        }

        // Menghitung dan menampilkan total jam kerja per hari serta hari tertinggi
        System.out.println("\n--- Daily Total Working Hours ---");
        int highestDayTotal = -1;
        int highestDayIndex = 0;

        for (int day = 0; day < 5; day++) {
            int dailyTotal = 0;
            for (int i = 0; i < numEmployees; i++) {
                dailyTotal += workHours[i][day];
            }
            System.out.println("Day " + (day + 1) + ": " + dailyTotal + " hrs");

            if (dailyTotal > highestDayTotal) {
                highestDayTotal = dailyTotal;
                highestDayIndex = day + 1;
            }
        }

        System.out.println("Highest total working hours is on Day " + highestDayIndex + " (" + highestDayTotal + " hrs).");
        
        sc.close();
    }

    public static int findMaxHours(int[] employeeHours) {
        int max = employeeHours[0];
        for (int i = 1; i < employeeHours.length; i++) {
            if (employeeHours[i] > max) {
                max = employeeHours[i];
            }
        }
        return max;
    }

    public static String determineOvertimeStatus(int totalHours) {
        if (totalHours > 40) {
            return "OVERTIME";
        } else {
            return "NO OVERTIME";
        }
    }
}
```

Contoh Output
```
Enter number of employees: 2

Enter name for employee #1: Sari
  Day 1 working hours (0-12): 8
  Day 2 working hours (0-12): 9
  Day 3 working hours (0-12): 10
  Day 4 working hours (0-12): 8
  Day 5 working hours (0-12): 9

Enter name for employee #2: Joko
  Day 1 working hours (0-12): 7
  Day 2 working hours (0-12): 8
  Day 3 working hours (0-12): 8
  Day 4 working hours (0-12): 6
  Day 5 working hours (0-12): 8

--- Employee Work Hours Summary ---
Sari -> Total: 44 hrs | Max in a day: 10 hrs | Status: OVERTIME
Joko -> Total: 37 hrs | Max in a day: 8 hrs | Status: NO OVERTIME

--- Daily Total Working Hours ---
Day 1: 15 hrs
Day 2: 17 hrs
Day 3: 18 hrs
Day 4: 14 hrs
Day 5: 17 hrs
Highest total working hours is on Day 3 (18 hrs).
```

### 1.3. Assignment 3: Student Grade Summary Using Functions

Deskripsi Program

Program ini menghitung nilai akhir (Final Grade) mahasiswa dengan jumlah mahasiswa yang dinamis (menggunakan perulangan do-while dengan konfirmasi y/n). Program memvalidasi setiap nilai yang diinput (0–100), menyimpan 5 nilai tugas ke dalam array 1D untuk dihitung rata-ratanya, menghitung nilai akhir melalui fungsi calculateFinalGrade, menentukan status kelulusan melalui fungsi determineStatus, serta merekapitulasi jumlah total mahasiswa, yang lulus (PASS), dan yang gagal (FAIL).

Kode Sumber (Java)
```
import java.util.Scanner;

public class StudentGradeAttendanceNo {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int totalStudents = 0;
        int passedCount = 0;
        int failedCount = 0;
        char addMore;

        do {
            System.out.print("\nEnter student name: ");
            String name = sc.nextLine();

            double quiz = inputValidScore(sc, "Quiz");
            double midterm = inputValidScore(sc, "Midterm");
            double finalExam = inputValidScore(sc, "Final Exam");

            double[] assignments = new double[5];
            double totalAssignment = 0;
            for (int i = 0; i < 5; i++) {
                assignments[i] = inputValidScore(sc, "Assignment #" + (i + 1));
                totalAssignment += assignments[i];
            }
            double avgAssignment = totalAssignment / 5.0;

            double finalGrade = calculateFinalGrade(quiz, midterm, finalExam, avgAssignment);
            String status = determineStatus(finalGrade);

            System.out.printf("Student: %s | Final Grade: %.2f | Status: %s%n", name, finalGrade, status);

            totalStudents++;
            if (status.equals("PASS")) {
                passedCount++;
            } else {
                failedCount++;
            }

            System.out.print("\nAdd another student? (y/n): ");
            addMore = sc.next().charAt(0);
            sc.nextLine(); // Membersihkan newline buffer

        } while (addMore == 'y' || addMore == 'Y');

        System.out.println("\n=== CLASS GRADE SUMMARY ===");
        System.out.println("Total students : " + totalStudents);
        System.out.println("Passed         : " + passedCount);
        System.out.println("Failed         : " + failedCount);

        sc.close();
    }

    // Fungsi bantuan untuk memvalidasi input nilai (0-100)
    public static double inputValidScore(Scanner sc, String label) {
        double score;
        while (true) {
            System.out.print("Enter " + label + " score (0-100): ");
            score = sc.nextDouble();
            if (score >= 0 && score <= 100) {
                return score;
            } else {
                System.out.println("Invalid score! Please enter a value between 0 and 100.");
            }
        }
    }

    public static double calculateFinalGrade(double quiz, double midterm, double finalExam, double avgAssignment) {
        return (0.35 * quiz) + (0.15 * midterm) + (0.30 * finalExam) + (0.20 * avgAssignment);
    }

    public static String determineStatus(double finalGrade) {
        if (finalGrade > 50) {
            return "PASS";
        } else {
            return "FAIL";
        }
    }
}
```

Contoh Output
```
Enter student name: Budi
Enter Quiz score (0-100): 80
Enter Midterm score (0-100): 75
Enter Final Exam score (0-100): 85
Enter Assignment #1 score (0-100): 90
Enter Assignment #2 score (0-100): 85
Enter Assignment #3 score (0-100): 80
Enter Assignment #4 score (0-100): 95
Enter Assignment #5 score (0-100): 90
Student: Budi | Final Grade: 82.35 | Status: PASS

Add another student? (y/n): y

Enter student name: Ani
Enter Quiz score (0-100): 40
Enter Midterm score (0-100): 50
Enter Final Exam score (0-100): 45
Enter Assignment #1 score (0-100): 50
Enter Assignment #2 score (0-100): 55
Enter Assignment #3 score (0-100): 45
Enter Assignment #4 score (0-100): 50
Enter Assignment #5 score (0-100): 50
Student: Ani | Final Grade: 45.00 | Status: FAIL

Add another student? (y/n): n

=== CLASS GRADE SUMMARY ===
Total students : 2
Passed         : 1
Failed         : 1
```

## Conclusion

Through this practicum session, we successfully reviewed and implemented one-dimensional arrays, two-dimensional arrays, and modular functions in Java to solve different data processing cases:

Array Structure Selection: One-dimensional arrays are effective for storing linear data of a single subject (internet speed tests and assignment scores), whereas two-dimensional arrays provide structured row-and-column mapping for multiple subjects over multiple periods (employee working hours across five days).

Modular Programming with Functions: Breaking down program logic—such as calculating averages, finding maximum values, computing weighted grades, and determining statuses—into independent functions called from main keeps the main program clean, improves readability, and prevents code duplication.

Input Validation & Dynamic Processing: Combining array manipulation and functions with loops (for, while, and do-while) enables robust input validation and dynamic record handling when the total number of entries is unknown beforehand.
