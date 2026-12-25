# Photo Desk: setup guide

Photo Desk is an app for your Mac. Dancers use an iPad at your desk to find their photos, tap the heart on the ones they
want, and see the total. Your staff then mark the order paid and send the photos to the dancer's phone with AirDrop.
Your photos and orders never go on the internet.

You do not need to know anything technical. Every step says what to click or tap, and what you should see. You find this guide in the
app too, also without internet: **Help**, **Photo Desk Setup Guide**. If you get stuck, write to us at info@heatsmanager.com.

**Your photos are safe.** Photo Desk never changes or deletes them. It only adds a small hidden folder called `.photo-desk` and the
"Selected Images" folders for orders, and only after you click Start.

**Try it before your first event.** Set up the Mac and the iPads at home, on a copy of a past event's folder (in Finder, right-click the
folder and choose **Duplicate**), and make a test order with a made-up name.

## Part 1: What you need

- A Mac with an Apple chip (M1 or newer) and macOS 15 or newer. To check: Apple menu, **About This Mac**.
- The iPad or iPads for the desk, with **iPadOS 15 or newer**. To check, on the iPad tap **Settings**, **General**,
  **About**, and read **Software Version**. If it is lower, update the iPad first (Settings, General, Software Update).
- The Mac and the iPads on the **same Wi-Fi**. Use your own router or phone hotspot. Some public or hotel Wi-Fi stops
  devices from seeing each other, and then Photo Desk cannot work.
- The file `Photo Desk.dmg`. On your events page, https://heatsmanager.com/c/me, click **Download for Mac** on the event's card.
- Your **Photo Desk key**, from the same card.

### How your folders should look

    Spring Ball 2026            the event name dancers see
      edits                     call it edits, so Photo Desk finds it
        12                      one folder per couple, named with the couple number
        241
          _FRI0012.jpg          the day, then the photo number
          _SAT0241.jpg
          Silvie                optional: a folder inside, with any name
            _SAT0310.jpg
        Awards                  optional: opens with the Awards button

- **Couple folders:** only the number, 1 to 4 digits. A photo of two couples goes into both folders.
- **Photos:** an underscore, then THU, FRI, SAT or SUN in capitals, then a number, as `.jpg`. The day is needed for the daily maximum.
- **Folders inside a couple folder:** for example one per partner, named Silvie, Sophie and Maria inside 317. Anyone who types 317 sees
  the loose photos and these folders, and taps a name to see the photos inside. The photos in them need the same kind of names.
- **Awards:** one folder called `Awards`, beside the couple folders. Every dancer can open it and sees all the photos in it.
- **Anything else** is skipped and never shown: other names, other file types, and other folders beside the couple folders.

The app shows this too: click **How should my folders look?** on the Event screen, or look in the Help menu. If you organize your photos
another way, tell us with **Send Feedback…** on the About screen.

## Part 2: Put Photo Desk on your Mac (once)

1. In **Downloads**, double-click `Photo Desk.dmg`. A window opens with the Photo Desk icon, an arrow, the Applications folder and this guide.
2. In that window, drag the **Photo Desk** icon onto the **Applications** folder. Then close the window.
3. Open your **Applications** folder (in Finder: **Go**, **Applications**) and double-click **Photo Desk**. The first time, the Mac says it could not check the app. This is expected:
   the app does not come from the App Store. Click **Done** (not Move to Trash).
4. Open **System Settings**, then **Privacy & Security**, and scroll down to the line about Photo Desk. Click **Open Anyway**,
   confirm, and enter your Mac password if asked. You should see **Paste your Photo Desk key**.
5. Click **Copy it from My events**. Your events page opens in the browser. On the event's card, under **Photo Desk**, click **Copy key**.
6. Go back to Photo Desk and click **Paste**. You should see **Key accepted** with your business, the event and the last day the key
   works. Click **Continue**.

From now on a double-click is enough.

### Your key

- **Each event has its own key.** It works from the moment you paste it until 3 days after the event. The **About** screen shows the
  event and the last day.
- **For the next event,** open the **Photo Desk** menu at the top left of the Mac's screen, choose **New Key…** and paste that event's key.
  While an event is running, **New Key…** is gray: click **Stop** first. If the old key has already expired, Photo Desk
  asks for the new one when it opens.
- **A running event never stops because of the key.** Only the next **Start** needs a key that works.
- **Another Mac:** paste the same key there. Photo Desk checks it without internet.
- **"This key does not work":** a part of it is missing. Click **Copy key** again and paste it again.
- If your key never expires, the About screen says so. There is nothing to change, and **New Key…** stays gray.

### Updates

When the Mac is on the internet, Photo Desk looks for a new version each time it opens. If there is one, the Event screen
says so: click **Show**, then **Update Now** on the About screen, and Photo Desk downloads it and opens again by itself. Your settings, orders and iPads stay as they
are. It never updates while an event is running. You can also look yourself: click **Check for Updates…** on the **About** screen or in the Photo Desk menu. If an update ever
fails, download the app again and repeat the steps above, choosing **Replace**.

## Part 3: Using Photo Desk at an event

### Start it

The very first time, Photo Desk opens on **Settings**: check your prices, type your e-Transfer address, choose your logo and click **Save
and Continue** (see "Settings" below). After that it opens on the **Event** screen.

1. Open **Photo Desk**. It remembers the last event. For another one, click **Choose Folder…** and pick the event's folder (or
   the edits folder inside it). If the Mac asks whether Photo Desk may access the folder, click **Allow**.
2. Check what it found: the event name, the folder, and the number of couples, photos and skipped files. Skipped files are
   not named like `_FRI0123.jpg`, so dancers will not see them. Nothing has been written to the folder yet.
3. Click **Start**. You should see a green **Running**, a square code, the web addresses and the **Staff PIN**. If the Mac asks
   to accept incoming network connections, click **Allow**.
4. **Leave Photo Desk open.** Closing its window quits it; during an event it asks first. While it is running it keeps the Mac awake
   (the screen may still go dark). Keep the Mac plugged in and do not close its lid, or the iPads lose it.

New photos you add to the couple folders show up by themselves within a few seconds. Previews are made while it runs, so the
first look at a big folder can be slow for a minute or two.

### Set up each iPad (once per iPad)

Do this with Photo Desk running. On the Mac, click **Add an iPad** at the top of the window.

1. On the iPad, open the **Camera**, point it at the square code and tap the link. You should see a page called **Set up
   this iPad**.
2. Tap **Download certificate**, then tap **Allow**.
3. Open **Settings**. Near the top tap **Profile Downloaded**. Tap **Install**, type the iPad's passcode, tap
   **Install** again, then **Done**.
4. In Settings go to **General**, **About**, **Certificate Trust Settings**. Switch on **Photo Desk CA** followed by your Mac's
   name, and tap **Continue**.
5. Go back to Safari and tap **Open Photo Desk**. You should see **no warning** and a screen with a logo and **Find your
   photos**.

An iPad keeps this setup at later events, as long as you use the same Mac. Later, just scan the code on the **Event** screen.
A different Mac needs these steps again. If the iPad can't find the Mac (page does not load): check both are on the same
Wi-Fi, check Photo Desk still says Running, and scan the code on the **Event** screen again: the address can change when the Mac
joins the Wi-Fi again. If the Mac window says its network connection
changed, click **Stop** and then **Start** first. If the Mac uses a
VPN, turn it off.

### Dancers at the desk

The iPad shows **Find your photos**. The dancer types their couple number on the number pad, taps the hearts on the
photos they want, taps **Finished**, checks the photos (a tap shows one full screen, swipe for the next) and the total,
enters name, email and phone, and taps **Confirm order**. The
iPad then says "Thank you" and to tell staff. They pay you in cash, by card at the desk, or by e-Transfer to
the address shown. Photo Desk never takes money itself. The price is $25 per photo and at most $250 per day, unless you change it in Settings.

If the couple's folder has folders inside, they show at the top with their names. The dancer taps one, chooses photos, goes back and can
choose more in other folders. It is all one order.

The **Awards** button under the number pad opens only the Awards folder. Choosing and ordering work the same way and cost the same. It
is a separate order from the couple's photos, and the order says Awards instead of a couple number.

Picks are saved on the Mac, so a dancer can leave and come back later by typing the number again. Partners who share a number also share
these picks: check the photos on the last screen before confirming. Picks in Awards are not saved.

### Staff

On the iPad, tap the small **lock icon** on the first screen and type the **Staff PIN** shown in the Photo Desk window.
**Cancel**, at the top left, goes back to the dancer screen.

- **Orders** lists every order from every iPad, newest first. Tap one to open it.
- Tap **Cash**, **Card** or **e-Transfer** when the dancer has paid. (**Undo** is there if you tapped by mistake.)
- The **For Heats Manager** line shows what to type into Heats Manager for that sale. You type it in by hand; Photo
  Desk does not talk to Heats Manager.
- Once an order is paid, tap **AirDrop** (it shows the number of photos). The iPad first gets the photos from the
  Mac (a bar shows), then a second button **Share by AirDrop** appears. Tap it, pick the dancer's phone in the iPad's
  share sheet, and the photos are sent. The order then shows **Delivered**. You can send it again if needed.
- **Whenever you walk away from the iPad, tap "Back to dancer screen"** (top right of the staff screens). This locks
  staff mode so a dancer cannot see orders. Leaving the Orders screen open is the one way to leak other dancers' details.

### Stop and restart (also in the middle of an event)

- To stop, click **Stop**, or quit Photo Desk. If an order is being saved at that moment, it finishes first (up to a minute).
- To start again, click **Start**. All orders and saved picks are still there and the Staff PIN is the same. Staff need to
  type it again, and iPads need their page reloaded. You do **not** need to redo the iPad setup.
- The Mac window lists all of the event's orders, also after a restart. To mark one paid or AirDrop it, use the lock icon on the iPad.

### Settings

Photo Desk opens here the first time; later, click **Settings** at the top of the window. **Do this once before your first event:** type your e-Transfer address (leave it empty and
dancers are offered only cash and card), and click **Choose Logo…** to show your own logo on the iPads. A PNG picture with a see-through
background looks best. Until you choose one, the iPads show the Photo Desk logo.

You can also change the price per photo, the most a dancer pays per day, and the Staff PIN. Click **Save**. If no event is running, that is all. If one is, the changes apply after a restart: click **Restart
Now** at a quiet moment, then reload the page on each iPad.

### Tell us what you think

Click **Send Feedback…** on the **About** screen or in the Help menu. It opens an email to us
(info@heatsmanager.com). Nothing is sent until you send it; besides what you write it holds only the app and macOS versions.

### Where things are

- **Order folders:** inside the couple's folder, `Selected Images (<couple>)- "<name>"`, holding full-size copies of
  the photos picked.
- **Order list and contact details** (names, emails, phones): a hidden file `.photo-desk/orders.jsonl` inside the edits
  folder. Hidden folders show in Finder when you press **Command, Shift and period**. Keep it private.
