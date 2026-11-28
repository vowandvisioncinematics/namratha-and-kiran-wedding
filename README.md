# Namratha & Kiran — Wedding Invitation

**Reception:** Friday, 1 January 2027 · 6:30 PM onwards
**Muhurtham:** Saturday, 2 January 2027 · 8:35 AM to 9:35 AM
**Venue:** Sun Palace, Thirumagondanahalli, Bengaluru, Karnataka 562107

Bride: Namratha, daughter of Smt. Rekha & Sri Suresh Babu
Groom: Kiran, son of Smt. Vasantha & Sri Nagaraj

## 1. Add Your Media Files

Place your files inside `assets/` using these names (or change the paths in `index.html`):

- **Music:** `assets/audio/wedding-song.mp3` (a soft built-in tune plays if this file is missing)
- **Photos:** `assets/photos/photo1.jpg`, `photo2.JPG`, `photo3.JPG`, `photo4.jpg`, `photo5.jpg`, `photo6.jpeg` to `photo10.jpeg`
  The `PHOTOS` list near the top of the script must match your file names exactly, including capital letters. `photo1` is also the hero photo. A photo that can't be found is hidden from the grid.
- **Videos:** `assets/videos/engagement-1.mp4`, `engagement-2.mp4`, `save-the-date-1.mp4`, `save-the-date-2.mp4`, `save-the-date-3.mp4`

*(Keep each video under 100 MB for GitHub, or host larger videos on YouTube/Cloudinary and paste the URLs in the `VIDEOS` list.)*

## 2. Exact Map Location

Near the top of the script, set `VENUE_MAPS_URL` to the hall's Google Maps share link (Maps → Share → Copy link).

## 3. Wishes (Supabase)

Wishes are saved to the `wishes` table and tagged with `WEDDING_ID = 'namratha-kiran-2027'`, so only this wedding's wishes are shown. Run this once in the Supabase SQL editor:

```sql
alter table wishes add column if not exists wedding text;
```

If Supabase can't be reached, wishes are kept on the visitor's own device.

## 4. Push to GitHub

```bash
git init
git add .
git commit -m "Namratha & Kiran wedding invitation"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

## 5. Deploy on Vercel

Import the repository at https://vercel.com/new with **Framework Preset: Other** and click **Deploy**.

---

Created by [@vowandvisioncinematics](https://github.com/vowandvisioncinematics)