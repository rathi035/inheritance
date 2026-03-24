# inheritance

package assign2;

public abstract class Employee {
	protected int empId;
    protected String name;

    public Employee(int empId, String name) {
        this.empId = empId;
        this.name = name;
    }

    public abstract double calculateSalary();

    public int getEmpId() {
        return empId;
    }

    public void display() {
        System.out.print("ID: " + empId + " | Name: " + name);
    }

}
package assign2;

public class PermanentEmployee extends Employee {
    private double basicSalary;
    private double bonus;

    public PermanentEmployee(int empId, String name, double basicSalary, double bonus) {
        super(empId, name);
        this.basicSalary = basicSalary;
        this.bonus = bonus;
    }

    @Override
    public double calculateSalary() {
        return basicSalary + bonus;
    }

    public void setSalaryDetails(double basic, double bonus) {
        this.basicSalary = basic;
        this.bonus = bonus;
    }

    @Override
    public void display() {
        super.display();
        System.out.println(" | Type: Perm | Salary: " + calculateSalary());
    }
}

package assign2;

public class TemporaryEmployee extends Employee {
    private int hoursWorked;
    private double ratePerHour;

    public TemporaryEmployee(int empId, String name, int hoursWorked, double ratePerHour) {
        super(empId, name);
        this.hoursWorked = hoursWorked;
        this.ratePerHour = ratePerHour;
    }

    @Override
    public double calculateSalary() {
        return hoursWorked * ratePerHour;
    }

    public void setSalaryDetails(int hours, double rate) {
        this.hoursWorked = hours;
        this.ratePerHour = rate;
    }

    @Override
    public void display() {
        super.display();
        System.out.println(" | Type: Temp | Salary: " + calculateSalary());
    }
}
package assign2;

import java.util.ArrayList;
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        ArrayList<Employee> list = new ArrayList<>();
        Scanner sc = new Scanner(System.in);
        int choice;

        do {
            System.out.println("\n1.Add Temp 2.Add Perm 3.Display 4.Search 5.Update 0.Exit");
            choice = sc.nextInt();

            switch (choice) {
                case 1:
                    list.add(new TemporaryEmployee(sc.nextInt(), sc.next(), sc.nextInt(), sc.nextDouble()));
                    break;
                case 2:
                    list.add(new PermanentEmployee(sc.nextInt(), sc.next(), sc.nextDouble(), sc.nextDouble()));
                    break;
                case 3:
                    for (Employee e : list) e.display();
                    break;
                case 4:
                    int sid = sc.nextInt();
                    for (Employee e : list) if (e.getEmpId() == sid) e.display();
                    break;
                case 5:
                    int uid = sc.nextInt();
                    for (Employee e : list) {
                        if (e.getEmpId() == uid) {
                            if (e instanceof TemporaryEmployee) {
                                ((TemporaryEmployee) e).setSalaryDetails(sc.nextInt(), sc.nextDouble());
                            } else {
                                ((PermanentEmployee) e).setSalaryDetails(sc.nextDouble(), sc.nextDouble());
                            }
                        }
                    }
                    break;
            }
        } while (choice != 0);
    }
}
