# Home Automation System

A Java-based GUI application for managing smart home devices with admin and homeowner controls. Features include device control (lights, gates), user management, and real-time system monitoring.

## Features

- **User Management**: Admin can create, update, and delete user accounts
- **Device Control**: Turn lights on/off with brightness adjustment, control gates
- **System Monitoring**: Real-time security and temperature monitoring
- **Multi-user Support**: Separate dashboards for Admin and Homeowner roles
- **Database Integration**: MySQL backend for persistent data storage
- **Multithreading**: Background monitoring thread for real-time updates

## Architecture

### OOP Concepts Implemented
- **Inheritance**: User (abstract) → Admin, Homeowner
- **Polymorphism**: Device (abstract) → Light, Gate with specific implementations
- **Interfaces**: IControllable for device operations
- **Exception Handling**: Custom DeviceOperationException
- **Collections & Generics**: ArrayList<User>, ArrayList<Device>

### Technologies
- **Language**: Java 8+
- **GUI**: Swing (JFrame, JPanel, JTabbedPane)
- **Database**: MySQL
- **Database Connectivity**: JDBC
- **Threading**: Java Threads (MonitoringThread)

## Prerequisites

- Java 8 or higher
- MySQL Server 8.0
- MySQL Connector/J 5.1.49 or compatible

## Setup Instructions

### 1. Database Setup
```bash
mysql -u root -p < home_automation_db.sql
```

### 2. Compile
```bash
javac HomeAutomationGUI.java
```

### 3. Run
```bash
java -cp ".;mysql-connector-java.jar" HomeAutomationGUI
```

## Default Credentials

- **Email**: admin@corp.com
- **Password**: securepass
- **Role**: Admin

## Database Configuration

Update the following in `HomeAutomationGUI.java` if needed:

```java
private static final String DB_URL = "jdbc:mysql://localhost:3306/home_automation_db";
private static final String USER = "root";
private static final String PASS = "your_password";
```

## Project Structure

```
.
├── HomeAutomationGUI.java       # Main application and GUI components
├── home_automation_db.sql       # Database schema
├── mysql-connector-java.jar     # MySQL JDBC driver
└── README.md                    # This file
```

## Key Classes

- `HomeAutomationGUI`: Main application entry point
- `User`: Abstract base class for user roles
- `Admin`, `Homeowner`: User role implementations
- `Device`: Abstract device class
- `Light`, `Gate`: Device implementations
- `UserDAO`, `DeviceDAO`: Database access objects
- `DBConnectionManager`: JDBC connection management
- `MonitoringThread`: Background monitoring service
- `DeviceOperationException`: Custom exception for device operations

## Usage

### Admin Dashboard
- View and manage all users
- Monitor system security and temperature
- Add/edit/delete user accounts

### Homeowner Dashboard
- Control connected devices (lights, gates)
- Adjust light brightness with slider
- View automation rules (placeholder for future expansion)

## Future Enhancements

- Advanced automation rules engine
- User authentication with proper hashing
- Device scheduling
- Mobile app integration
- REST API backend
- Cloud deployment

## License

MIT License

## Author

Avnish

## Troubleshooting

**"MySQL JDBC Driver not found"**
- Ensure `mysql-connector-java.jar` is in the same directory as compiled classes
- Use the correct classpath: `java -cp ".;mysql-connector-java.jar" HomeAutomationGUI`

**"Unknown database"**
- Run the SQL setup script: `mysql -u root -p < home_automation_db.sql`
- Verify MySQL is running

**Connection refused**
- Check MySQL service is running
- Verify connection credentials in `DBConnectionManager`
