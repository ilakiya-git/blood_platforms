# BloodPlatform - Quick Start Guide

## 🚀 Getting Started

### Prerequisites
- Node.js (v14+)
- MongoDB (running locally or Atlas connection)
- npm or yarn

### 1. Install Dependencies

**Backend:**
```bash
cd backend
npm install
```

**Frontend:**
```bash
cd frontend
npm install
```

### 2. Start the Application

**Backend (Terminal 1):**
```bash
cd backend
npm start
```
✅ Backend running on: http://localhost:5000

**Frontend (Terminal 2):**
```bash
cd frontend
npm start
```
✅ Frontend running on: http://localhost:3000

### 3. Open in Browser
Navigate to: **http://localhost:3000**

---

## 👥 Create Test Accounts

### Account 1: Donor
```
Email: donor@example.com
Password: password123
Name: John Donor
Blood Group: O+
City: New York
Contact: 555-0101
Age: 30
Donor Type: Both
```

### Account 2: Recipient
```
Email: recipient@example.com
Password: password123
Name: Jane Recipient
City: New York
Contact: 555-0102
```

### Account 3: Hospital
```
Email: hospital@example.com
Password: password123
Hospital Name: Care Hospital
Registration ID: HOS123456
City: New York
Contact: 555-0103
Address: 123 Medical Street
```

### Account 4: Admin
```
Email: admin@example.com
Password: password123
Name: Admin User
```

---

## 🎯 Feature Walkthrough

### As a Donor ✅
1. **Login** with donor account
2. **View Profile** - See your current donor information
3. **Edit Profile** - Click "Edit Profile" button
   - Update blood group, organs, contact, location
   - Select organs you want to donate
4. **Toggle Status** - Set availability to Available/Unavailable
5. **See Updates** - Profile changes saved instantly

### As a Recipient 🔍
1. **Login** with recipient account
2. **Search for Donors**
   - Filter by city
   - Select blood group
   - Choose organ type
   - Click "Search" button
3. **View Results** - See available donors in card view
4. **Make Requests**
   - Click "Create Request" for normal request
   - Click "Trigger Emergency" for urgent needs
5. **Track Requests** - Go to "My Requests" tab
   - View all your requests
   - Check status (Pending/Fulfilled)
   - See urgency levels

### As a Hospital 🏥
1. **Login** with hospital account
2. **Manage Requests Tab**
   - View all blood/organ requests
   - See urgency: Normal/High/Emergency
   - Mark as "Fulfill" or "Cancel"
   - Track history
3. **Donor Database Tab**
   - Search donors by city/blood group
   - View donor details
   - Check availability status
   - Get contact information
4. **See Statistics**
   - Total available donors
   - Emergency requests count
   - Pending vs fulfilled

### As Admin 📊
1. **Login** with admin account
2. **Overview Tab**
   - See system statistics
   - View blood group distribution
   - View organ type distribution
   - Request status summary
3. **Donors Tab**
   - List all registered donors
   - Check blood groups
   - View availability status
4. **Requests Tab**
   - Track all system requests
   - See urgency levels
   - Monitor fulfillment status

---

## 🎨 UI Features

### Search & Filters
- **City Search** - Type city name (partial matching works)
- **Blood Group** - Select from: A+, A-, B+, B-, AB+, AB-, O+, O-
- **Organ Types** - Choose from: Kidney, Liver, Heart, Lung, Pancreas, Cornea
- **Emergency Mode** - Broadcast to all hospitals instantly

### Status Indicators
- 🟢 **Green** - Available, Fulfilled, Verified
- 🟡 **Yellow** - Pending, Normal urgency
- 🔴 **Red** - Emergency, Away, Unavailable
- 🔵 **Blue** - Information, High priority

### Responsive Design
- ✅ Works on mobile phones
- ✅ Works on tablets
- ✅ Works on desktop
- ✅ Auto-adjusting layouts

---

## 📱 Key Endpoints

### Authentication
- `POST /api/auth/register` - Create new account
- `POST /api/auth/login` - Login

### Data Retrieval
- `GET /api/donors/search?city=&bloodGroup=` - Search donors
- `GET /api/hospitals` - Get all hospitals
- `GET /api/requests` - Get all requests

### Actions
- `POST /api/requests` - Create new request
- `PUT /api/requests/{id}/status` - Update request
- `PUT /api/donors/toggle-availability` - Toggle donor status

---

## 🐛 Troubleshooting

### Port Already in Use
```bash
# Kill process on port 5000
netstat -ano | findstr :5000
taskkill /PID <PID> /F

# Kill process on port 3000
netstat -ano | findstr :3000
taskkill /PID <PID> /F
```

### Database Connection Failed
- Ensure MongoDB is running
- Check connection string in `backend/config/db.js`
- Verify MongoDB URL: `mongodb://127.0.0.1:27017/lifelink_db`

### Modules Not Found
```bash
# Reinstall dependencies
rm -rf node_modules package-lock.json
npm install
```

### Page Not Loading
- Clear browser cache (Ctrl+Shift+Del)
- HardRefresh (Ctrl+Shift+R)
- Check browser console for errors (F12)

---

## 📊 Database Info

### Collections Used:
- **users** - User authentication
- **donors** - Donor profiles
- **hospitals** - Hospital info
- **requests** - Blood/Organ requests
- **bloodstocks** - Blood inventory
- **organavailabilities** - Organ tracking
- **updatelogs** - System logs

---

## 🔐 Security

### JWT Token
- Tokens stored in localStorage
- Expires after 1 day
- Automatically included in API requests
- Secure password hashing with bcryptjs

### Role-Based Access
- **Donor** - Can manage own profile
- **Recipient** - Can search donors, create requests
- **Hospital** - Can view donors, manage requests
- **Admin** - Full system access

---

## 🎓 Tips & Tricks

1. **Emergency Broadcast** - Reaches all hospitals instantly
2. **Update Your Availability** - Turn off when not willing to donate
3. **Check Email** - Notifications sent for requests (when implemented)
4. **Share Contact Details** - Hospitals see your info in requests
5. **Use Exact City Names** - For better search results
6. **Admin Dashboard** - Gives complete platform visibility

---

## 📞 Support

If you encounter issues:
1. Check browser console (F12)
2. Check server terminal for errors
3. Verify all dependencies installed
4. Ensure MongoDB is running
5. Review FEATURES_IMPLEMENTED.md for details

---

## ✨ Next Steps

1. **Test All Features** - Create accounts and test each role
2. **Add Sample Data** - Register multiple donors/hospitals
3. **Testing** - Use emergency requests to test notifications
4. **Customize** - Modify colors, text, and features as needed
5. **Deploy** - Use provided architecture for deployment

---

**Status:** ✅ Ready to Use  
**Version:** 1.0.0  
**Last Updated:** April 7, 2026
