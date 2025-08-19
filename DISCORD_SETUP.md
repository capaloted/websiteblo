# 🔗 Discord Webhook Setup Guide

## 📋 **How to Set Up Discord Notifications**

### **Step 1: Create a Discord Webhook**
1. **Go to your Discord server**
2. **Right-click on the channel** where you want to receive notifications
3. **Select "Edit Channel"**
4. **Go to "Integrations" tab**
5. **Click "Create Webhook"**
6. **Give it a name** (e.g., "Bloxify Transactions")
7. **Copy the webhook URL**

### **Step 2: Update the Website**
1. **Open `robux-marketplace.html`** in a text editor
2. **Find this line:**
   ```javascript
   const webhookUrl = 'YOUR_DISCORD_WEBHOOK_URL_HERE';
   ```
3. **Replace it with your actual webhook URL:**
   ```javascript
   const webhookUrl = 'https://discord.com/api/webhooks/YOUR_ACTUAL_WEBHOOK_URL';
   ```

### **Step 3: Test It**
1. **Open the website** in your browser
2. **Go to Buy or Sell page**
3. **Choose an amount and click the button**
4. **Check your Discord channel** for the notification!

## 🎯 **What You'll See in Discord**

Each transaction will show:
- 🎮 **Transaction Type** (BUY or SELL)
- 💰 **Robux Amount**
- 💷 **Total Value** in pounds
- 🔢 **Transaction Number**
- ⏰ **Timestamp**

## ⚠️ **Important Notes**

- **Keep your webhook URL private** - don't share it publicly
- **The webhook will only work** when you replace the placeholder URL
- **Each transaction** generates a unique transaction number
- **Users will see a popup** with their transaction number to share on Discord

## 🚀 **Ready to Go!**

Once you've updated the webhook URL, your Bloxify website will automatically send transaction notifications to your Discord server! 🎉
