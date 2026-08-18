# Premium Tournament Website

A complete full-stack tournament registration and management platform.

## Features

✅ User Registration & Authentication
✅ Tournament Management
✅ Team Registration
✅ Payment Integration Ready
✅ Admin Dashboard
✅ Real-time Data Collection
✅ Email Notifications
✅ Responsive Design

## Tech Stack

- **Frontend**: HTML5, CSS3, JavaScript
- **Backend**: Node.js, Express.js
- **Database**: MongoDB
- **Authentication**: JWT (JSON Web Tokens)

## Project Structure

```
MANGAL/
├── frontend/              # Frontend files
│   ├── index.html
│   ├── css/
│   ├── js/
│   └── pages/
├── backend/               # Backend API
│   ├── routes/
│   ├── models/
│   ├── controllers/
│   ├── middleware/
│   ├── config/
│   └── server.js
├── database/              # Database schemas
├── .env.example
├── package.json
└── README.md
```

## Installation

### Prerequisites
- Node.js (v14+)
- MongoDB
- npm or yarn

### Setup

1. Clone the repository
```bash
git clone https://github.com/Mangal313/MANGAL.git
cd MANGAL
```

2. Install dependencies
```bash
npm install
```

3. Create `.env` file
```bash
cp .env.example .env
```

4. Configure environment variables in `.env`

5. Start the server
```bash
npm start
```

6. Open browser and navigate to `http://localhost:3000`

## API Endpoints

### Users
- `POST /api/users/register` - Register new user
- `POST /api/users/login` - User login
- `GET /api/users/profile` - Get user profile
- `PUT /api/users/profile` - Update profile

### Tournaments
- `GET /api/tournaments` - List all tournaments
- `POST /api/tournaments` - Create tournament (admin)
- `GET /api/tournaments/:id` - Get tournament details
- `PUT /api/tournaments/:id` - Update tournament (admin)

### Registrations
- `POST /api/registrations` - Register for tournament
- `GET /api/registrations` - Get user registrations
- `DELETE /api/registrations/:id` - Cancel registration

### Teams
- `POST /api/teams` - Create team
- `GET /api/teams` - List teams
- `PUT /api/teams/:id` - Update team
- `DELETE /api/teams/:id` - Delete team

## Database Schema

### Users
```
- _id
- email (unique)
- password (hashed)
- firstName
- lastName
- phoneNumber
- country
- city
- createdAt
- updatedAt
```

### Tournaments
```
- _id
- name
- description
- startDate
- endDate
- location
- maxTeams
- registrationDeadline
- registrationFee
- status
- createdBy
- createdAt
```

### Registrations
```
- _id
- userId
- tournamentId
- teamId
- registrationDate
- paymentStatus
- paymentDate
- status
```

## License

MIT

## Support

For issues and questions, please create a GitHub issue.
