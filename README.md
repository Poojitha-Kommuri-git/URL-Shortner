# 🔗 URL Shortener

A simple URL shortener that works entirely in your browser. No server required!

## 📋 What It Does

- Shorten long URLs into compact links
- Store URLs in your browser
- Track how many times you visit each URL
- Works completely offline

## ✨ Features

- ✅ **No Installation** - Just open the HTML file
- ✅ **No Server** - Everything runs in your browser
- ✅ **Works Offline** - Uses browser localStorage
- ✅ **Click Tracking** - See visit counts
- ✅ **Modern UI** - Beautiful and responsive design

## 🛠️ Technologies

- HTML5
- CSS3
- JavaScript (Vanilla)
- localStorage

## 🚀 How to Use

### Setup (2 steps!)

1. Download `url-shortener-simple.html`
2. Double-click to open in browser

**That's it!** No installation needed.

### Using the App

1. **Enter a long URL** (must start with http:// or https://)
2. **Click "Shorten"**
3. **Copy the short URL**
4. **Click on the short URL** to be redirected

### Manage URLs

- **Copy** - Copy short URL to clipboard
- **Visit** - Open the original URL
- **Delete** - Remove URL from list

## 📂 Project Structure

```
url-shortener/
└── url-shortener-simple.html    (single file - that's all!)
```

## 💡 How It Works

1. You enter a long URL
2. App generates a random 6-character code (e.g., `aBc123`)
3. Saves the URL mapping in browser storage
4. Creates a short URL using hash: `file.html#aBc123`
5. When you click the short URL, it redirects you automatically

## ⚠️ Important Notes

- **Personal Use Only** - Short URLs only work on your browser
- **Not for Sharing** - Others can't use your short URLs
- **Local Storage** - URLs saved only in your browser
- **No Sync** - Won't work across different devices

## 🎯 Perfect For

- ✅ Personal bookmarks
- ✅ Learning HTML/CSS/JavaScript
- ✅ Quick URL organization
- ✅ Testing concepts

## 🐛 Troubleshooting

**URLs not saving?**
- Check if browser allows localStorage
- Try a different browser

**Short URLs not working?**
- Make sure you include the `#code` part
- URL must exist in your list

**"Invalid URL format"?**
- URL must start with `http://` or `https://`
- ✅ Correct: `https://google.com`
- ❌ Wrong: `google.com`

## 📖 Example

```
Input:  https://www.example.com/very/long/url/path/here
Output: file:///C:/path/url-shortener.html#aBc123

Click the short URL → Automatically redirects to the long URL
```

## 🎨 Features

- Statistics dashboard (total URLs & clicks)
- One-click copy to clipboard
- Responsive design (works on mobile)
- Clean, modern interface
- Purple gradient theme

---

**Simple. Fast. No Setup Required.** 🚀

Just open and use!