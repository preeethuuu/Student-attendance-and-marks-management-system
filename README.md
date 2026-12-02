# Student-attendance-and-marks-management-system
This is a complete, single-file Java console application for a Student Attendance and Marks Management System.

import java.io.*;
import java.util.*;

public class StudentManagement {

    static final String ADMIN_PASSWORD = "admin123";
    static final String DATA_FILE = "student_data.txt";
    static final String REPORT_FILE = "report.txt";
    static final String[] SUBJECTS = {"DDCO", "DSA", "Java", "M3", "OS"};
    static final int N = SUBJECTS.length;
    static final int MAX_MARKS = 100;
    static final int PASS_MARKS = 50;   // 50 or more = pass
    static final double MIN_ATTENDANCE = 75.0;

    static ArrayList<Student> students = new ArrayList<>();
    static Scanner sc = new Scanner(System.in);

    
    static class Student {
        String usn;
        String name;
        int[] held = new int[N];
        int[] attended = new int[N];
        int[] marks = new int[N];

        Student(String usn, String name) {
            this.usn = usn;
            this.name = name;
        }

        double subjectAttendance(int i) {
            return held[i] == 0 ? 0 : attended[i] * 100.0 / held[i];
        }

        double overallAttendance() {
            int h = 0, a = 0;
            for (int i = 0; i < N; i++) {
                h += held[i];
                a += attended[i];
            }
            return h == 0 ? 0 : a * 100.0 / h;
        }

        int total() {
            int t = 0;
            for (int m : marks) t += m;
            return t;
        }

        double percentage() {
            return total() * 100.0 / (MAX_MARKS * N);
        }

        boolean passed() {
            for (int m : marks) if (m < PASS_MARKS) return false;
            return true;
        }

        String grade() {
            if (!passed()) return "F";
            double p = percentage();
            if (p >= 90) return "S";
            if (p >= 80) return "A";
            if (p >= 70) return "B";
            if (p >= 60) return "C";
            return "D";
        }

        
        String toFileString() {
            StringBuilder sb = new StringBuilder(usn + "," + name);
            for (int i = 0; i < N; i++) {
                sb.append(",").append(held[i]).append(",").append(attended[i]).append(",").append(marks[i]);
            }
            return sb.toString();
        }

        static Student fromFileString(String line) {
            String[] p = line.split(",");
            Student s = new Student(p[0], p[1]);
            for (int i = 0; i < N; i++) {
                s.held[i] = Integer.parseInt(p[2 + i * 3]);
                s.attended[i] = Integer.parseInt(p[3 + i * 3]);
                s.marks[i] = Integer.parseInt(p[4 + i * 3]);
            }
            return s;
        }
    }

    
    static void loadData() {
        File f = new File(DATA_FILE);
        if (!f.exists()) return;
        try (BufferedReader br = new BufferedReader(new FileReader(f))) {
            String line;
            while ((line = br.readLine()) != null) {
                if (line.trim().isEmpty()) continue;
                try {
                    students.add(Student.fromFileString(line));
                } catch (Exception e) {
                    System.out.println("Skipped a corrupted line in " + DATA_FILE);
                }
            }
        } catch (IOException e) {
            System.out.println("Could not read data file: " + e.getMessage());
        }
    }

    static void saveData() {
        try (PrintWriter pw = new PrintWriter(new FileWriter(DATA_FILE))) {
            for (Student s : students) pw.println(s.toFileString());
        } catch (IOException e) {
            System.out.println("Could not save data: " + e.getMessage());
        }
    }

   
    static int readInt(String prompt, int min, int max) {
        while (true) {
            System.out.print(prompt);
            try {
                int v = Integer.parseInt(sc.nextLine().trim());
                if (v >= min && v <= max) return v;
                System.out.println("  Enter a number between " + min + " and " + max + ".");
            } catch (NumberFormatException e) {
                System.out.println("  Invalid number. Try again.");
            }
        }
    }

    static String readString(String prompt) {
        while (true) {
            System.out.print(prompt);
            String s = sc.nextLine().trim().replace(",", " ");
            if (!s.isEmpty()) return s;
            System.out.println("  Input cannot be empty.");
        }
    }

    static int pickSubject() {
        for (int i = 0; i < N; i++) System.out.println("  " + (i + 1) + ". " + SUBJECTS[i]);
        return readInt("Choose subject: ", 1, N) - 1;
    }

    static Student findByUsn(String usn) {
        for (Student s : students) {
            if (s.usn.equalsIgnoreCase(usn)) return s;
        }
        return null;
    }

    static String trunc(String s, int len) {
        return s.length() <= len ? s : s.substring(0, len - 1) + ".";
    }

    static String line(int n) {
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < n; i++) sb.append('-');
        return sb.toString();
    }

    
    static void addStudent() {
        String usn = readString("Enter USN: ").toUpperCase();
        if (findByUsn(usn) != null) {
            System.out.println("A student with this USN already exists.");
            return;
        }
        String name = readString("Enter name: ");
        students.add(new Student(usn, name));
        saveData();
        System.out.println("Student added.");
    }

    static void editName() {
        Student s = findByUsn(readString("Enter USN: "));
        if (s == null) {
            System.out.println("Student not found.");
            return;
        }
        System.out.println("Current name: " + s.name);
        s.name = readString("New name: ");
        saveData();
        System.out.println("Name updated.");
    }

    static void deleteStudent() {
        Student s = findByUsn(readString("Enter USN to delete: "));
        if (s == null) {
            System.out.println("Student not found.");
            return;
        }
        System.out.print("Delete " + s.name + "? (y/n): ");
        if (sc.nextLine().trim().equalsIgnoreCase("y")) {
            students.remove(s);
            saveData();
            System.out.println("Student deleted.");
        } else {
            System.out.println("Cancelled.");
        }
    }

    static void markAttendance() {
        if (students.isEmpty()) {
            System.out.println("No students yet.");
            return;
        }
        int sub = pickSubject();
        System.out.println("\nAttendance for " + SUBJECTS[sub] + "  (P = present, A = absent)");
        for (Student s : students) {
            while (true) {
                System.out.print("  " + s.usn + " " + trunc(s.name, 18) + " : ");
                String in = sc.nextLine().trim().toUpperCase();
                if (in.equals("P")) {
                    s.held[sub]++;
                    s.attended[sub]++;
                    break;
                } else if (in.equals("A")) {
                    s.held[sub]++;
                    break;
                }
                System.out.println("  Type P or A only.");
            }
        }
        saveData();
        System.out.println("Attendance saved.");
    }

    static void enterMarks() {
        if (students.isEmpty()) {
            System.out.println("No students yet.");
            return;
        }
        System.out.println("  1. One student, all subjects");
        System.out.println("  2. One subject, all students");
        int mode = readInt("Choose: ", 1, 2);

        if (mode == 1) {
            Student s = findByUsn(readString("Enter USN: "));
            if (s == null) {
                System.out.println("Student not found.");
                return;
            }
            for (int i = 0; i < N; i++) {
                s.marks[i] = readInt("  " + SUBJECTS[i] + " (0-" + MAX_MARKS + "): ", 0, MAX_MARKS);
            }
        } else {
            int sub = pickSubject();
            for (Student s : students) {
                s.marks[sub] = readInt("  " + s.usn + " " + trunc(s.name, 18) + " (0-" + MAX_MARKS + "): ", 0, MAX_MARKS);
            }
        }
        saveData();
        System.out.println("Marks saved.");
    }

    static void searchStudent() {
        String key = readString("Enter USN or part of name: ").toLowerCase();
        boolean found = false;
        for (Student s : students) {
            if (s.usn.toLowerCase().contains(key) || s.name.toLowerCase().contains(key)) {
                printDetails(s);
                found = true;
            }
        }
        if (!found) System.out.println("No match found.");
    }

    static void printDetails(Student s) {
        System.out.println("\n" + line(58));
        System.out.println("USN  : " + s.usn);
        System.out.println("Name : " + s.name);
        System.out.println(line(58));
        System.out.println(String.format("%-10s %-12s %-10s %-8s %-6s", "Subject", "Attended", "Attend%", "Marks", "Result"));
        for (int i = 0; i < N; i++) {
            String att = s.attended[i] + "/" + s.held[i];
            String flag = (s.held[i] > 0 && s.subjectAttendance(i) < MIN_ATTENDANCE) ? " !" : "";
            System.out.println(String.format("%-10s %-12s %-10s %-8d %-6s",
                    SUBJECTS[i], att, String.format("%.1f%%", s.subjectAttendance(i)) + flag,
                    s.marks[i], s.marks[i] >= PASS_MARKS ? "Pass" : "Fail"));
        }
        System.out.println(line(58));
        System.out.println(String.format("Overall attendance : %.2f%%", s.overallAttendance()));
        System.out.println(String.format("Total              : %d / %d", s.total(), MAX_MARKS * N));
        System.out.println(String.format("Percentage         : %.2f%%", s.percentage()));
        System.out.println("Grade              : " + s.grade() + (s.passed() ? "  (PASS)" : "  (FAIL)"));
        if (s.overallAttendance() < MIN_ATTENDANCE && s.overallAttendance() > 0) {
            System.out.println("Warning            : Attendance shortage (! = below " + MIN_ATTENDANCE + "%)");
        }
        System.out.println(line(58));
    }

    static String buildTable(List<Student> list, boolean withRank) {
        StringBuilder sb = new StringBuilder();
        String head = String.format("%-5s%-12s %-18s %8s %7s %8s %-5s %-5s",
                withRank ? "Rank" : "", "USN", "Name", "Attend%", "Total", "Marks%", "Grade", "Result");
        sb.append(head).append("\n").append(line(head.length())).append("\n");
        int rank = 1;
        for (Student s : list) {
            sb.append(String.format("%-5s%-12s %-18s %8.2f %7d %8.2f %-5s %-5s",
                    withRank ? String.valueOf(rank++) : "", s.usn, trunc(s.name, 18),
                    s.overallAttendance(), s.total(), s.percentage(), s.grade(),
                    s.passed() ? "Pass" : "Fail")).append("\n");
        }
        return sb.toString();
    }

    static void viewAll() {
        if (students.isEmpty()) {
            System.out.println("No students yet.");
            return;
        }
        System.out.println();
        System.out.print(buildTable(students, false));
    }

    static ArrayList<Student> sortedByMarks() {
        ArrayList<Student> copy = new ArrayList<>(students);
        copy.sort((a, b) -> b.total() - a.total());
        return copy;
    }

    static void rankList() {
        if (students.isEmpty()) {
            System.out.println("No students yet.");
            return;
        }
        System.out.println("\nRANK LIST (by total marks)");
        System.out.print(buildTable(sortedByMarks(), true));
    }

    static void lowAttendanceList() {
        boolean any = false;
        double p = MIN_ATTENDANCE / 100.0;
        System.out.println("\nSubjects below " + MIN_ATTENDANCE + "% attendance:");
        for (Student s : students) {
            for (int i = 0; i < N; i++) {
                if (s.held[i] > 0 && s.subjectAttendance(i) < MIN_ATTENDANCE) {
                    
                    int need = (int) Math.ceil((p * s.held[i] - s.attended[i]) / (1 - p) - 1e-9);
                    System.out.println(String.format("  %-12s %-18s %-6s %6.2f%%   needs %d more class(es) in a row",
                            s.usn, trunc(s.name, 18), SUBJECTS[i], s.subjectAttendance(i), need));
                    any = true;
                }
            }
        }
        if (!any) System.out.println("  None. Everyone is above the limit.");
    }

    static void classStatistics() {
        if (students.isEmpty()) {
            System.out.println("No students yet.");
            return;
        }
        System.out.println("\nCLASS STATISTICS (" + students.size() + " students)");
        System.out.println(String.format("%-8s %8s %-22s %-22s %6s %8s",
                "Subject", "Average", "Highest", "Lowest", "Pass", "Avg Att%"));
        System.out.println(line(82));
        for (int i = 0; i < N; i++) {
            int sum = 0, pass = 0;
            double attSum = 0;
            Student hi = students.get(0), lo = students.get(0);
            for (Student s : students) {
                sum += s.marks[i];
                attSum += s.subjectAttendance(i);
                if (s.marks[i] >= PASS_MARKS) pass++;
                if (s.marks[i] > hi.marks[i]) hi = s;
                if (s.marks[i] < lo.marks[i]) lo = s;
            }
            System.out.println(String.format("%-8s %8.2f %-22s %-22s %6d %8.2f",
                    SUBJECTS[i], sum * 1.0 / students.size(),
                    hi.marks[i] + " (" + trunc(hi.name, 14) + ")",
                    lo.marks[i] + " (" + trunc(lo.name, 14) + ")",
                    pass, attSum / students.size()));
        }
        int allPass = 0;
        for (Student s : students) if (s.passed()) allPass++;
        System.out.println(line(82));
        System.out.println(String.format("Passed all subjects: %d / %d  (%.1f%%)",
                allPass, students.size(), allPass * 100.0 / students.size()));
        Student top = sortedByMarks().get(0);
        System.out.println("Topper: " + top.name + " (" + top.usn + ") - " + top.total() + "/" + (MAX_MARKS * N));
    }

    static void exportReport() {
        if (students.isEmpty()) {
            System.out.println("No students yet.");
            return;
        }
        try (PrintWriter pw = new PrintWriter(new FileWriter(REPORT_FILE))) {
            pw.println("STUDENT ATTENDANCE & MARKS REPORT");
            pw.println("Generated: " + new Date());
            pw.println("Subjects : " + String.join(", ", SUBJECTS));
            pw.println();
            pw.print(buildTable(sortedByMarks(), true));
            pw.println();
            pw.println("Subject-wise marks:");
            pw.println(String.format("%-12s %-18s %s", "USN", "Name", String.join("  ", SUBJECTS)));
            for (Student s : sortedByMarks()) {
                StringBuilder row = new StringBuilder(String.format("%-12s %-18s", s.usn, trunc(s.name, 18)));
                for (int i = 0; i < N; i++) {
                    row.append(String.format(" %" + Math.max(SUBJECTS[i].length(), 3) + "d ", s.marks[i]));
                }
                pw.println(row);
            }
            System.out.println("Report saved to " + REPORT_FILE);
        } catch (IOException e) {
            System.out.println("Could not write report: " + e.getMessage());
        }
    }

    static boolean login() {
        for (int attempt = 1; attempt <= 3; attempt++) {
            System.out.print("Enter admin password: ");
            if (sc.nextLine().trim().equals(ADMIN_PASSWORD)) return true;
            System.out.println("Wrong password. Attempts left: " + (3 - attempt));
        }
        return false;
    }

    static void printMenu() {
        System.out.println("\n========== STUDENT ATTENDANCE & MARKS SYSTEM ==========");
        System.out.println(" 1. Add student            7. Rank list");
        System.out.println(" 2. Mark attendance        8. Low attendance list");
        System.out.println(" 3. Enter / update marks   9. Class statistics");
        System.out.println(" 4. Search student        10. Export report to file");
        System.out.println(" 5. View all students     11. Edit student name");
        System.out.println(" 6. Delete student        12. Exit");
    }

    public static void main(String[] args) {
        System.out.println("=== Student Attendance & Marks Management System ===");
        if (!login()) {
            System.out.println("Too many wrong attempts. Exiting.");
            return;
        }
        loadData();
        System.out.println("Loaded " + students.size() + " student record(s).");

        while (true) {
            printMenu();
            int choice = readInt("Enter choice: ", 1, 12);
            switch (choice) {
                case 1: addStudent(); break;
                case 2: markAttendance(); break;
                case 3: enterMarks(); break;
                case 4: searchStudent(); break;
                case 5: viewAll(); break;
                case 6: deleteStudent(); break;
                case 7: rankList(); break;
                case 8: lowAttendanceList(); break;
                case 9: classStatistics(); break;
                case 10: exportReport(); break;
                case 11: editName(); break;
                case 12:
                    saveData();
                    System.out.println("Data saved. Goodbye!");
                    return;
            }
        }
    }
}
