# Last.fm to Spotify

Takes the current top songs from Last.fm and turns them into a playlist on your Spotify account.

<p align="center">
  <img src="docs/top.png" alt="Table of top songs with their artists" width="720">
</p>

<p align="center"><sub>Sample songs. With your Last.fm key the list is the real chart.</sub></p>

1. **Top** shows the songs Last.fm says people are listening to.
2. **Create** makes an empty playlist with the name you give.
3. Back on **Top**, the songs are looked up on Spotify and added.
4. **View** shows what is in the playlist now.

## Run it

You need a [Last.fm API key](https://www.last.fm/api/account/create), your Spotify user ID, and a Spotify access token that may edit playlists.

```bash
git clone https://github.com/enwsbayar/spotify-lastfm-integration.git
cd spotify-lastfm-integration
pip install flask requests
```

Put the three values in `secrets_file.py`:

```python
def spotify_user_id():
  return 'your_id'

def spotify_token():
  return 'your_token'

def last_fm_api_key():
  return 'your_key'
```

```bash
python app.py
```

Open http://127.0.0.1:5000. Spotify tokens expire after an hour. If adding songs stops working, get a new one. Do not commit the file with your real keys in it.

MIT License
