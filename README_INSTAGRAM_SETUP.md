# Instagram Auto-Fetch Setup Guide

This guide explains how to set up automatic fetching of Instagram posts.

## Option 1: Using Instagram Graph API (Recommended)

### Prerequisites:
1. Instagram Business Account or Creator Account
2. Facebook Page connected to your Instagram account
3. Facebook Developer Account

### Steps:

1. **Create a Facebook App**
   - Go to https://developers.facebook.com/
   - Click "My Apps" → "Create App"
   - Choose "Business" type
   - Fill in app details

2. **Add Instagram Basic Display Product**
   - In your app dashboard, go to "Add Products"
   - Find "Instagram Basic Display" and click "Set Up"
   - Follow the setup wizard

3. **Get Your Instagram User ID**
   - Go to https://www.instagram.com/your_username/
   - Right-click → View Page Source
   - Search for "profilePage_" and find the ID number
   - Or use: https://www.instagram.com/web/search/topsearch/?query=your_username

4. **Generate Access Token**
   - Go to Graph API Explorer: https://developers.facebook.com/tools/explorer/
   - Select your app
   - Generate a User Token with `instagram_basic` and `pages_show_list` permissions
   - Exchange for a Long-Lived Token (valid for 60 days)

5. **Add to Environment Variables**
   - Create a `.env.local` file in your project root
   - Add:
     ```
     INSTAGRAM_USER_ID=your_user_id
     INSTAGRAM_ACCESS_TOKEN=your_access_token
     ```

6. **Restart Your Development Server**
   - The API route will now automatically fetch new posts

## Option 2: Using Fallback URLs (Current Setup)

If you don't want to set up the API, the app will use the fallback URLs defined in the component. You can manually update these URLs in `components/Instagram.tsx`.

## Features:

- ✅ Auto-fetches new posts every 30 minutes
- ✅ Manual refresh button
- ✅ Falls back to hardcoded URLs if API fails
- ✅ No API setup required (works with fallback URLs)

## Notes:

- Instagram API has rate limits
- Access tokens expire and need to be refreshed
- For production, consider using a service to manage token refresh
- The API route automatically falls back to hardcoded URLs if not configured

