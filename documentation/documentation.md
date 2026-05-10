# Online Visiting Card Creation Project - Academic Documentation

## Project Description
The **Online Visiting Card Creation Project** is a web-based application designed to streamline the process of designing and ordering visiting cards. The system caters to two primary users: Members and Admins. Members can create custom cards, upload designs, and place orders. Admins manage the system by reviewing designs, approving requests, and generating bills.

## Technologies Used
- **Frontend**: React.js (with Axios for API communication)
- **Backend**: ASP.NET Core Web API (RESTful architecture)
- **Database**: SQL Server
- **ORM**: Entity Framework Core
- **Diagramming**: PlantUML

## UML Diagrams
The project includes the following UML diagrams located in the `/diagrams` directory:
1. **Use Case Diagram**: Illustrates the interactions between the Member and Admin actors and the system's key functionalities.
2. **Class Diagram**: Defines the structural blueprint of the system, including entities like `User`, `Member`, `Admin`, `Card`, `Order`, `Bill`, and `Design`.
3. **Sequence Diagram**: Details the step-by-step process of **Member Registration**, showing the communication between the Frontend, Backend, and Database.

## Register Module
The Register module allows new users to join the platform. 
- **Frontend**: A clean, responsive form built with React. It includes fields for Full Name, Email, Password, and Phone Number. It handles input validation and provides feedback via success or error messages.
- **Backend**: An `AuthController` with a `Register` endpoint. It validates the request, checks for existing users in the SQL Server database, and persists new user data using Entity Framework Core.

## How to Run the Project

### Prerequisites
- .NET SDK (8.0 or later)
- Node.js and npm
- SQL Server (LocalDB recommended)

### Backend Setup
1. Navigate to the `backend/` directory.
2. Update the connection string in `appsettings.json` if necessary.
3. Run migrations and start the server:
   ```bash
   dotnet run
   ```

### Frontend Setup
1. Navigate to the `frontend/` directory.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```

### Database Initialization
The system uses Entity Framework Core. You can apply the migrations using:
```bash
dotnet ef database update
```
*(Alternatively, the table will be created automatically if you use `EnsureCreated` in a development environment, though migrations are preferred.)*
