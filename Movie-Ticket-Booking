import java.util.ArrayList;
import java.util.Scanner;

public class Main {

    
    static class Movie {
        String name;
        String time;
        int seatsAvailable;

        Movie(String name, String time, int seatsAvailable) {
            this.name = name;
            this.time = time;
            this.seatsAvailable = seatsAvailable;
        }

        
        public String toString() {
            return name + " | " + time + " | Seats: " + seatsAvailable;
        }
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        ArrayList<Movie> movies = new ArrayList<>();

        
        movies.add(new Movie("Inception", "10:00 AM", 5));
        movies.add(new Movie("Avengers: Endgame", "1:00 PM", 7));
        movies.add(new Movie("Interstellar", "4:00 PM", 6));

        int choice = 0;
        do {
            System.out.println("\n=== Movie Ticket Booking ===");
            System.out.println("1. View Movies");
            System.out.println("2. Book Ticket");
            System.out.println("3. Exit");
            System.out.print("Enter choice: ");

          
            while (!sc.hasNextInt()) {
                System.out.println("Invalid input! Please enter a number.");
                sc.next(); // discard invalid token
                System.out.print("Enter choice: ");
            }
            choice = sc.nextInt();
            sc.nextLine(); // consume newline

            switch (choice) {
                case 1:
                    viewMovies(movies);
                    break;
                case 2:
                    bookTicket(movies, sc);
                    break;
                case 3:
                    System.out.println("Thank you for using the booking system!");
                    break;
                default:
                    System.out.println("Invalid choice! Please try again.");
            }
        } while (choice != 3);

        sc.close();
    }

    static void viewMovies(ArrayList<Movie> movies) {
        System.out.println("\nAvailable Movies:");
        for (int i = 0; i < movies.size(); i++) {
            System.out.println((i + 1) + ". " + movies.get(i));
        }
    }

    static void bookTicket(ArrayList<Movie> movies, Scanner sc) {
        if (movies.isEmpty()) {
            System.out.println("No movies available.");
            return;
        }
        viewMovies(movies);
        System.out.print("Enter movie number to book: ");

        while (!sc.hasNextInt()) {
            System.out.println("Invalid input! Please enter a number.");
            sc.next();
            System.out.print("Enter movie number to book: ");
        }
        int num = sc.nextInt();
        sc.nextLine();

        if (num >= 1 && num <= movies.size()) {
            Movie m = movies.get(num - 1);
            if (m.seatsAvailable > 0) {
                m.seatsAvailable--;
                System.out.println("✅ Ticket booked for " + m.name + " at " + m.time);
            } else {
                System.out.println("❌ Sorry, no seats available!");
            }
        } else {
            System.out.println("Invalid movie number!");
        }
    }
}
