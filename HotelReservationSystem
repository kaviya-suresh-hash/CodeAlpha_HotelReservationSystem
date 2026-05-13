package code;
import java.util.*;
import java.io.*;
class Room {
    int no; String type; boolean booked;
    Room(int n,String t){ no=n; type=t; }
}

class Booking {
    int id,roomNo; String name,type; double amt;
    Booking(int i,String n,int r,String t,double a){
        id=i; name=n; roomNo=r; type=t; amt=a;
    }
}
public class HotelReservationSystem {
	    static ArrayList<Room> rooms=new ArrayList<>();
	    static ArrayList<Booking> bookings=new ArrayList<>();
	    static int id=1001;

	    public static void main(String[] args) throws Exception {
	        Scanner sc=new Scanner(System.in);
	        rooms.add(new Room(101,"Standard"));
	        rooms.add(new Room(102,"Standard"));
	        rooms.add(new Room(201,"Deluxe"));
	        rooms.add(new Room(301,"Suite"));
	        int ch;
	        do{
	            System.out.println("\n1.View Rooms\n2.Book Room\n3.Cancel Booking\n4.View Bookings\n5.Exit");
	            System.out.print("Enter Choice: ");
	            ch=sc.nextInt();

	            switch(ch){
                    case 1:
	                    System.out.println("\nAvailable Rooms");
	                    for(Room r:rooms)
	                        if(!r.booked)
	                            System.out.println(r.no+" - "+r.type);
	                    break;
	                case 2:
	                    sc.nextLine();
	                    System.out.print("Enter Name: ");
	                    String name=sc.nextLine();
	                    System.out.print("Enter Room Type: ");
	                    String type=sc.nextLine();

	                    boolean found=false;

	                    for(Room r:rooms){
	                        if(!r.booked && r.type.equalsIgnoreCase(type)){
	                            r.booked=true;
	                            double amt=type.equalsIgnoreCase("Standard")?2000:
	                                       type.equalsIgnoreCase("Deluxe")?4000:7000;
	                            Booking b=new Booking(id++,name,r.no,r.type,amt);
	                            bookings.add(b);

	                            FileWriter fw=new FileWriter("booking.txt",true);
	                            fw.write("ID:"+b.id+" Name:"+b.name+
	                                     " Room:"+b.roomNo+
	                                     " Type:"+b.type+
	                                     " Amount:"+b.amt+"\n");
	                            fw.close();
	                            System.out.println("Room Booked Successfully");
	                            System.out.println("Payment Rs."+amt+" Received");
	                            found=true;
	                            break; }
	                    }
	                    if(!found) System.out.println("No Room Available");
	                    break;
	                case 3:
	                    System.out.print("Enter Booking ID: ");
	                    int x=sc.nextInt();

	                    for(int i=0;i<bookings.size();i++){
	                        if(bookings.get(i).id==x){

	                            for(Room r:rooms)
	                                if(r.no==bookings.get(i).roomNo)
	                                    r.booked=false;
	                            bookings.remove(i);
	                            System.out.println("Booking Cancelled");
	                            break; }
	                    }
	                    break;
	                case 4:
	                    System.out.println("\nBooking Details");
	                    for(Booking b:bookings)
	                        System.out.println("ID:"+b.id+
	                                " Name:"+b.name+
	                                " Room:"+b.roomNo+
	                                " Type:"+b.type+
	                                " Amount:"+b.amt);
	                    break;
	                case 5:
	                    System.out.println("Thank You"); }
	        } while(ch!=5);
	        sc.close();
	    }
	}

