# Community Chat Setup Guide

## Overview

The community chat feature allows men in the program to connect, share experiences, and support each other. It includes:

- **User Authentication** - Sign up/sign in with email and username
- **Real-time Chat** - Live messaging with other users
- **Online Status** - See who's currently active
- **Protected Routes** - Community access requires authentication

## Setup Instructions

### 1. Create Supabase Project

1. Go to [supabase.com](https://supabase.com) and create a new project
2. Note your project URL and anon key

### 2. Configure Environment Variables

Create a `.env` file in the project root with:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
VITE_OPENAI_API_KEY=your_openai_api_key
```

### 3. Set Up Database Schema

1. Go to your Supabase project dashboard
2. Navigate to SQL Editor
3. Run the SQL commands from `supabase-schema.sql`

### 4. Configure Authentication

1. In Supabase dashboard, go to Authentication > Settings
2. Enable email confirmations (optional)
3. Configure any additional auth settings as needed

### 5. Enable Real-time

1. In Supabase dashboard, go to Database > Replication
2. Enable real-time for the `community_messages` table

## Features

### Authentication
- **Sign Up**: Email, password, and username required
- **Sign In**: Email and password
- **Auto-redirect**: Authenticated users are redirected from auth page
- **Protected Routes**: Community page requires authentication

### Community Chat
- **Real-time Messages**: Live updates using Supabase subscriptions
- **User Profiles**: Display usernames and online status
- **Message History**: Loads last 50 messages
- **Online Users**: Shows who's currently active (last 5 minutes)
- **Responsive Design**: Works on mobile and desktop

### Security
- **Row Level Security**: Database-level security policies
- **User Isolation**: Users can only modify their own data
- **Input Validation**: Client and server-side validation

## Database Schema

### Users Table
```sql
- id (UUID, Primary Key)
- email (TEXT, Unique)
- username (TEXT, Unique)
- avatar_url (TEXT, Optional)
- created_at (TIMESTAMP)
- last_seen (TIMESTAMP)
```

### Community Messages Table
```sql
- id (UUID, Primary Key)
- user_id (UUID, Foreign Key)
- content (TEXT)
- created_at (TIMESTAMP)
```

## API Functions

### Authentication
- `signUp(email, password, username)` - Create new account
- `signIn(email, password)` - Sign in existing user
- `signOut()` - Sign out current user
- `getCurrentUser()` - Get current user data

### Community Chat
- `getCommunityMessages(limit)` - Load message history
- `sendCommunityMessage(content)` - Send new message
- `subscribeToMessages(callback)` - Real-time message subscription
- `updateUserLastSeen()` - Update online status
- `getOnlineUsers()` - Get currently online users

## Usage

### For Users
1. **Sign Up**: Create account with email, password, and username
2. **Access Community**: Navigate to Community tab (requires authentication)
3. **Chat**: Send messages and see real-time responses
4. **Connect**: See other online users and engage in conversations

### For Developers
1. **Environment Setup**: Configure Supabase credentials
2. **Database Setup**: Run schema SQL commands
3. **Testing**: Test authentication and real-time features
4. **Deployment**: Deploy with environment variables

## Security Considerations

- All database operations use Row Level Security
- User authentication is handled by Supabase Auth
- Real-time subscriptions are secured
- Input validation on both client and server
- No sensitive data stored in client-side code

## Troubleshooting

### Common Issues

1. **Authentication Errors**
   - Check environment variables
   - Verify Supabase project settings
   - Ensure email confirmation is configured correctly

2. **Real-time Not Working**
   - Enable real-time in Supabase dashboard
   - Check network connectivity
   - Verify subscription setup

3. **Database Errors**
   - Run schema SQL commands
   - Check RLS policies
   - Verify table permissions

### Debug Mode

Enable debug logging by adding to your environment:
```env
VITE_DEBUG=true
```

## Future Enhancements

- **Message Reactions**: Like/heart messages
- **User Profiles**: Extended profile information
- **Message Threads**: Reply to specific messages
- **File Sharing**: Share images and documents
- **Moderation**: Admin tools for content moderation
- **Notifications**: Push notifications for new messages 