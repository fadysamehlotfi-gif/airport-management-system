// ============================================================
//  Airport Management System
//  Data Structures Project
//  ============================================================
#include <bits/stdc++.h>
using namespace std;

// ============================================================
//  1) Stack (linked stack) - used for the undo history
// ============================================================
template <typename T>
struct Node {
    T data;
    Node<T>* next;

    Node(T value) {
        data = value;
        next = NULL;
    }
};

template <typename T>
class LLStack {
private:
    Node<T>* top;

public:
    LLStack() { top = NULL; }

    ~LLStack() {
        while (!isEmpty()) pop();
    }

    LLStack(const LLStack&) = delete;
    LLStack& operator=(const LLStack&) = delete;

    bool isEmpty() const { return top == NULL; }

    void push(const T& element) {
        Node<T>* newNode = new Node<T>(element);
        newNode->next = top;
        top = newNode;
    }

    T pop() {
        if (isEmpty()) throw std::underflow_error("stack underflow");
        Node<T>* temp = top;
        T val = temp->data;
        top = top->next;
        delete temp;
        return val;
    }

    T peek() const {
        if (isEmpty()) throw std::underflow_error("stack underflow");
        return top->data;
    }
};

// ============================================================
//  2) Circular Linked List - used for planes / flights / passengers
// ============================================================
template <typename T>
class node {
public:
    T data;
    node<T>* next;

    node(T value) {
        data = value;
        next = NULL;
    }
};

template <typename T>
class CList {
private:
    node<T>* head;

public:
    CList() {
        head = NULL;
    }

    CList(const CList&) = delete;
    CList& operator=(const CList&) = delete;

    ~CList() {
        clear();
    }
    //clear all nodes
    void clear() {
        if (isempty()) return;

        node<T>* last = head;
        while (last->next != head) {
            last = last->next;
        }
        last->next = NULL;

        node<T>* current = head;
        while (current != NULL) {
            node<T>* nextnode = current->next;
            delete current;
            current = nextnode;
        }
        head = NULL;
    }

    // the list is empty
    bool isempty() {
        return head == NULL;
    }

    // add values from head (front)
    void addtohead(T val) {
        node<T>* newnode = new node<T>(val);
        if (isempty()) {
            head = newnode;
            newnode->next = head;
            return;
        }

        node<T>* last = head;
        while (last->next != head) {
            last = last->next;
        }

        newnode->next = head;
        last->next = newnode;
        head = newnode;
    }

    // add values from tail (last)
    void addtotail(T val) {
        node<T>* newnode = new node<T>(val);
        if (isempty()) {
            head = newnode;
            newnode->next = head;
            return;
        }

        node<T>* last = head;
        while (last->next != head) {
            last = last->next;
        }

        last->next = newnode;
        newnode->next = head;
    }

    // searching of ID / value
    T* find(const T& val) {
        if (isempty()) return NULL;

        node<T>* current = head;
        do {
            if (current->data == val) {
                return &(current->data);
            }
            current = current->next;
        } while (current != head);

        return NULL;
    }
    //delet by id

    bool deletby_id(const T& val) {
        if (isempty()) return false;

        node<T>* current = head;
        node<T>* last = head;
        while (last->next != head) {
            last = last->next;
        }
        node<T>* prev = last;

        do {
            if (current->data == val) {
                if (current == head && current->next == head) {
                    delete current;
                    head = NULL;
                }
                else if (current == head) {
                    head = head->next;
                    last->next = head;
                    delete current;
                }
                else {
                    prev->next = current->next;
                    delete current;
                }
                return true;
            }
            prev = current;
            current = current->next;
        } while (current != head);

        return false;
    }

    // deleting values from head (front)
    T deletfromhead() {
        if (isempty()) {
            cout << "list is empty" << endl;
            throw std::out_of_range("list is empty");
        }
        if (head->next == head) {
            T val = head->data;
            delete head;
            head = NULL;
            return val;
        }

        node<T>* last = head;
        while (last->next != head) {
            last = last->next;
        }
        node<T>* temp = head;
        T val = temp->data;
        head = head->next;
        last->next = head;

        delete temp;
        return val;
    }

    // deleting values from tail (end)
    T deletfromtail() {
        if (isempty()) {
            cout << "list is empty" << endl;
            throw std::out_of_range("list is empty");
        }
        if (head->next == head) {
            T val = head->data;
            delete head;
            head = NULL;
            return val;
        }

        node<T>* current = head;
        while (current->next->next != head) {
            current = current->next;
        }

        node<T>* last = current->next;
        T val = last->data;
        current->next = head;

        delete last;
        return val;
    }

    // display the list
    void printlist() {
        if (isempty()) {
            cout << "THE list is empty" << endl;
            return;
        }

        node<T>* current = head;
        cout << "list elemint is : ";
        do {
            cout << current->data << " ";
            current = current->next;
        } while (current != head);
    }

    // count the values of the list
    int countlist() {
        if (isempty()) return 0;

        int count = 0;
        node<T>* current = head;
        do {
            count++;
            current = current->next;
        } while (current != head);
        return count;
    }

    void printAllItems() {
        if (isempty()) {
            cout << "List is empty.\n";
            return;
        }

        node<T>* current = head;
        do {
            current->data.display();
            current = current->next;
        } while (current != head);
    }
};

// ============================================================
//  3) Airport system: Plane, Flight, Passenger, Employee, main
// ============================================================
// ======================= Plane =======================
class Plane {
public:
    int id;
    int capacity;

    Plane() { id = 0; capacity = 20; }
    Plane(int planeId, int cap) { id = planeId; capacity = cap; }

    bool operator==(const Plane& other) const { return id == other.id; }

    void display() const {
        cout << "Plane ID: " << id << " | Capacity: " << capacity << " seats" << endl;
    }
};

// ======================= Flight =======================
class Flight {
public:
    int id;
    string time;
    double price;
    string flightclass;
    int freeseats;
    int planeID;
    string seats[20];      
    Flight() {
        id = 0; time = ""; price = 0.0; flightclass = "";
        freeseats = 20; planeID = 0;
        for (int i = 0; i < 20; i++) seats[i] = "free";
    }

    Flight(int flightId, string flightTime, double flightPrice, string cls, int pID) {
        id = flightId; time = flightTime; price = flightPrice;
        flightclass = cls; freeseats = 20; planeID = pID;
        for (int i = 0; i < 20; i++) seats[i] = "free";
    }

    bool operator==(const Flight& other) const { return id == other.id; }

   
    int findFreeseat() {
        for (int i = 0; i < 20; i++) {          
            if (seats[i] == "free") return i + 1;
        }
        return -1;
    }

    bool bookSeat(int seatNo, string name) {
        if (freeseats == 0) { cout << "No available seats." << endl; return false; }
        if (seatNo < 1 || seatNo > 20) { cout << "Invalid seat number." << endl; return false; }
        if (seats[seatNo - 1] != "free") { cout << "Seat " << seatNo << " is already booked." << endl; return false; }
        seats[seatNo - 1] = name;
        freeseats--;
        return true;
    }

    bool cancelSeat(int seatNo) {
        if (seatNo < 1 || seatNo > 20) return false;  
        if (seats[seatNo - 1] == "free") return false;
        seats[seatNo - 1] = "free";
        freeseats++;
        return true;
    }

    double totalPrice(int numberOfSeats) { return numberOfSeats * price; }

    void display() {
        cout << "\nFlight ID: " << id
             << "\nTime: " << time
             << "\nPrice: " << price
             << "\nClass: " << flightclass
             << "\nFree Seats: " << freeseats
             << "\nPlane ID: " << planeID << endl;
        for (int i = 0; i < 20; i++) {                 
            cout << "Seat " << i + 1 << " = " << seats[i] << endl;
        }
        if (freeseats == 0) cout << "The flight is full." << endl;
        cout << "-------------------" << endl;
    }
};

// ======================= Passenger =======================
class Passenger {
public:
    int id;
    string name;
    int age;
    string email;
    string phone;
    string country;
    string nationality;
    string seatClass;
    double paidAmount;
    int seatNo;
    int flightId;

    Passenger() {
        id = 0; name = ""; age = 0; email = ""; phone = "";
        country = ""; nationality = ""; seatClass = "";
        paidAmount = 0.0; seatNo = 0; flightId = 0;
    }

    Passenger(int i, string n, int fId = 0, int sNo = 0) {
        id = i; name = n; age = 0; email = ""; phone = "";
        country = ""; nationality = ""; seatClass = "";
        paidAmount = 0.0; seatNo = sNo; flightId = fId;
    }

    bool operator==(const Passenger& other) const {
        if (other.id != 0) return id == other.id;
        return name == other.name;
    }

    void display() const {
        cout << "\nID: " << id
             << "\nName: " << name
             << "\nAge: " << age
             << "\nEmail: " << email
             << "\nPhone: " << phone
             << "\nCountry: " << country
             << "\nNationality: " << nationality
             << "\nFlight ID: " << flightId
             << "\nClass: " << seatClass
             << "\nSeat No: " << seatNo
             << "\nPaid: " << paidAmount
             << "\n-------------------\n";
    }
};

// ======================= Employee =======================
class Employee {
public:
    string id;
    string name;
    int age;
    double salary;
    string category;
    string phone;
    string password;

    Employee() { id = ""; name = ""; age = 0; salary = 0.0; category = ""; phone = ""; password = ""; }

    Employee(string i, string n, int a, double s, string c, string p, string pw = "") {
        id = i; name = n; age = a; salary = s; category = c; phone = p; password = pw;
    }

    bool checkPassword(const string& pw) const { return password == pw; }

    bool operator==(const Employee& other) const { return id == other.id; }

    void display() const {
        cout << "\nID: " << id
             << "\nName: " << name
             << "\nAge: " << age
             << "\nSalary: " << salary
             << "\nCategory: " << category
             << "\nPhone: " << phone
             << "\n-------------------\n";
    }

    void viewFlights(CList<Flight>& flights) const {
        cout << "\n--- Flights viewed by Employee: " << name << " ---\n";
        flights.printAllItems();
    }
    void viewPlanes(CList<Plane>& planes) const {
        cout << "\n--- Planes viewed by Employee: " << name << " ---\n";
        planes.printAllItems();
    }
    void viewPassengers(CList<Passenger>& passengers) const {
        cout << "\n--- Passengers viewed by Employee: " << name << " ---\n";
        passengers.printAllItems();
    }
};

// ======================= booking record =======================
struct BookingRecord {
    int passengerId;
    int flightId;
    int seatNo;
};

// ======================= Global data structures =======================
CList<Plane>     planes;
CList<Flight>    flights;
CList<Passenger> passengers;
CList<Employee>  employees;
LLStack<BookingRecord> bookingHistory;   

// ======================= Operations =======================
void addPlane() {
    int id, cap;
    cout << "Plane ID: ";
    cin >> id;
    if (planes.find(Plane(id, 0)) != NULL) { cout << "Plane ID already exists.\n"; return; }
    cout << "Capacity (max 20): ";
    cin >> cap;
    if (cap < 1 || cap > 20) cap = 20;
    planes.addtotail(Plane(id, cap));
    cout << "Plane added.\n";
}

void addFlight() {
    int id, pid;
    string t, cls;
    double price;

    cout << "Flight ID: ";
    cin >> id;
    if (flights.find(Flight(id, "", 0, "", 0)) != NULL) { cout << "Flight ID already exists.\n"; return; }
    cout << "Time (e.g. 14:30): ";
    cin >> t;
    cout << "Price per seat: ";
    cin >> price;
    cout << "Class (Economy/Business): ";
    cin >> cls;
    cout << "Plane ID: ";
    cin >> pid;
    if (planes.find(Plane(pid, 0)) == NULL) { cout << "No plane with this ID. Add the plane first.\n"; return; }

    flights.addtotail(Flight(id, t, price, cls, pid));
    cout << "Flight added.\n";
}

void bookTicket() {
    cout << "\n--- Available flights ---\n";
    flights.printAllItems();

    int fid, pid, seat;
    cout << "Flight ID: ";
    cin >> fid;
    Flight* f = flights.find(Flight(fid, "", 0, "", 0));
    if (f == NULL) { cout << "Flight not found.\n"; return; }
    if (f->freeseats == 0) { cout << "This flight is full.\n"; return; }

    cout << "Passenger ID: ";
    cin >> pid;
    if (pid <= 0) { cout << "ID must be a positive number.\n"; return; }
    if (passengers.find(Passenger(pid, "")) != NULL) { cout << "Passenger ID already exists.\n"; return; }

    string name;
    cout << "Name: ";
    cin.ignore();              
    getline(cin, name);       

    Passenger p(pid, name);
    cout << "Age: ";
    cin >> p.age;
    cout << "Email: ";
    cin >> p.email;
    cout << "Phone: ";
    cin >> p.phone;
    cout << "Country: ";
    cin >> p.country;
    cout << "Nationality: ";
    cin >> p.nationality;

    f->display();
    cout << "Seat number (0 = auto assign): ";
    cin >> seat;
    if (seat == 0) seat = f->findFreeseat();

    if (!f->bookSeat(seat, p.name)) return;   
    p.flightId   = fid;
    p.seatNo     = seat;
    p.seatClass  = f->flightclass;
    p.paidAmount = f->totalPrice(1);

    passengers.addtotail(p);
    BookingRecord rec = { pid, fid, seat };
    bookingHistory.push(rec);

    cout << "Booked seat " << seat << ". Total paid: " << p.paidAmount << endl;
}


bool cancelBooking(int pid) {
    Passenger* p = passengers.find(Passenger(pid, ""));
    if (p == NULL) return false;

    Flight* f = flights.find(Flight(p->flightId, "", 0, "", 0));
    if (f != NULL) f->cancelSeat(p->seatNo);

    passengers.deletby_id(Passenger(pid, ""));
    return true;
}

void cancelTicket() {
    int pid;
    cout << "Passenger ID: ";
    cin >> pid;
    if (cancelBooking(pid)) cout << "Booking cancelled.\n";
    else cout << "Passenger not found.\n";
}

void undoLastBooking() {
    if (bookingHistory.isEmpty()) { cout << "Nothing to undo.\n"; return; }
    BookingRecord rec = bookingHistory.pop();
    if (cancelBooking(rec.passengerId))
        cout << "Last booking undone (passenger " << rec.passengerId << ", seat " << rec.seatNo << ").\n";
    else
        cout << "That booking was already cancelled.\n";
}

void searchPassenger() {
    int pid;
    cout << "Passenger ID: ";
    cin >> pid;
    Passenger* p = passengers.find(Passenger(pid, ""));
    if (p) p->display(); else cout << "Not found.\n";
}

void addEmployee() {
    string id, name, cat, ph, pw;
    int age;
    double sal;

    cout << "Employee ID: ";
    cin >> id;
    if (employees.find(Employee(id, "", 0, 0, "", "")) != NULL) { cout << "Employee ID already exists.\n"; return; }

    cout << "Name: ";
    cin.ignore();
    getline(cin, name);
    cout << "Age: ";
    cin >> age;
    cout << "Salary: ";
    cin >> sal;
    cout << "Category: ";
    cin >> cat;
    cout << "Phone: ";
    cin >> ph;
    cout << "Password: ";
    cin >> pw;

    employees.addtotail(Employee(id, name, age, sal, cat, ph, pw));
    cout << "Employee added.\n";
}


Employee* employeeLogin() {
    string id, pw;
    cout << "Employee ID: ";
    cin >> id;
    Employee* e = employees.find(Employee(id, "", 0, 0, "", ""));
    if (e == NULL) { cout << "Employee not found.\n"; return NULL; }

    for (int attempt = 1; attempt <= 3; attempt++) {
        cout << "Password: ";
        cin >> pw;
        if (e->checkPassword(pw)) return e;
        cout << "Wrong password (" << attempt << "/3).\n";
    }
    cout << "Too many failed attempts.\n";
    return NULL;
}

void passengerMenu() {
    int c;
    do {
        cout << "\n--- Passenger Menu ---\n1) Book ticket\n0) Back\n";
        cout << "Choice: ";
        cin >> c;
        if (c == 1) bookTicket();
        else if (c != 0) cout << "Invalid choice.\n";
    } while (c != 0);
}

void employeeMenu(Employee* e) {
    cout << "Welcome " << e->name << "!\n";
    int c;
    do {
        cout << "\n--- Employee Menu ---\n"
             << "1) Add plane\n"
             << "2) Add flight\n"
             << "3) Cancel ticket\n"
             << "4) Undo last booking\n"
             << "5) Search passenger\n"
             << "6) Add employee\n"
             << "7) View flights\n"
             << "8) View planes\n"
             << "9) View passengers\n"
             << "0) Logout\n";
        cout << "Choice: ";
        cin >> c;
        switch (c) {
            case 1: addPlane(); break;
            case 2: addFlight(); break;
            case 3: cancelTicket(); break;
            case 4: undoLastBooking(); break;
            case 5: searchPassenger(); break;
            case 6: addEmployee(); break;
            case 7: e->viewFlights(flights); break;
            case 8: e->viewPlanes(planes); break;
            case 9: e->viewPassengers(passengers); break;
            case 0: cout << "Logged out.\n"; break;
            default: cout << "Invalid choice.\n";
        }
    } while (c != 0);
}

// ======================= main =======================
int main() {
    
    employees.addtotail(Employee("admin", "Admin", 30, 0, "Manager", "000", "1234"));

    int choice;
    do {
        cout << "\n===== AIRPORT SYSTEM =====\n"
             << "1) Passenger\n"
             << "2) Employee\n"
             << "0) Exit\n";
        cout << "Choice: ";
        cin >> choice;

        if (choice == 1) {
            passengerMenu();
        } else if (choice == 2) {
            Employee* e = employeeLogin();
            if (e != NULL) employeeMenu(e);
        } else if (choice == 0) {
            cout << "Goodbye!\n";
        } else {
            cout << "Invalid choice.\n";
        }
    } while (choice != 0);

    return 0;
}
