#include <iostream>
#include <fstream>
#include <string>
#include <map>
using namespace std;

map<string, string> users; // username -> password

// Load existing users from file
void loadUsers() {
    ifstream file("users.txt");
    string username, password;
    while (file >> username >> password) {
        users[username] = password;
    }
    file.close();
}

// Save new user to file
void saveUser(const string& username, const string& password) {
    ofstream file("users.txt", ios::app); // append mode
    file << username << " " << password << endl;
    file.close();
}

// Registration function
void registerUser() {
    string username, password;
    cout << "Enter a username: ";
    cin >> username;

    if (users.find(username) != users.end()) {
        cout << "❌ Username already exists. Try another.\n";
        return;
    }

    cout << "Enter a password: ";
    cin >> password;

    users[username] = password;
    saveUser(username, password);
    cout << "✅ Registration successful!\n";
}

// Login function
void loginUser() {
    string username, password;
    cout << "Enter username: ";
    cin >> username;
    cout << "Enter password: ";
    cin >> password;

    if (users.find(username) != users.end() && users[username] == password) {
        cout << "✅ Login successful! Welcome " << username << ".\n";
    } else {
        cout << "❌ Invalid username or password.\n";
    }
}

int main() {
    loadUsers();
    int choice;

    do {
        cout << "\n=== Login & Registration System
