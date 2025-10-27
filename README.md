import java.util.Random;

public class App {
    public static void main(String[] args) throws Exception {

        student s1 = new student("Anne", "Junior", 3.9, 101);
        student s2 = new student("Jerry", "Freshman", 3.0, 102);
        student s3 = new student("Gilbert", "Junior", 3.7, 103);
        student s4 = new student("Dianna", "Senior", 3.5, 104);
        student s5 = new student("Cole", "Senior", 3.8, 105);

        s1.isHonorRoll();
        s2.isHonorRoll();
        s3.isHonorRoll();
        s4.isHonorRoll();
        s5.isHonorRoll();

        Random rand = new Random();
        int randomId = 101 + rand.nextInt(5);
        System.out.println("\nToday's random free lunch ID is: " + randomId + "\n");// didnt put in main class bc it kept pringing after every statement

        s1.getsFreeLunch(randomId);
        s2.getsFreeLunch(randomId);
        s3.getsFreeLunch(randomId);
        s4.getsFreeLunch(randomId);
        s5.getsFreeLunch(randomId);




    }
}
// What I learned: I learned how to use main class to create objects and call methods from another class.
    import java.util.Random;

public class student {

    String name;
    String year;
    double gpa;
    int id;

    public student(String n, String y, double g, int i) {
        name = n;
        year = y;
        gpa = g;
        id = i;
    }

   
    void isHonorRoll() {
        if (this.gpa > 3.6) {
            System.out.println(this.name + " is an Honor Roll student!");
        } else {
            System.out.println(this.name + " is not on the Honor Roll.");
        }
    }

  
    void getsFreeLunch(int randomId) {
        if (this.id == randomId) {
            System.out.println(this.name + " gets a free lunch today!");
        } else {
            System.out.println(this.name + " does not get a free lunch today :(.");
        }
    }
}
// What I learned: I learned how to make a separate class with variables and methods that work with the main class.


      
    



    
