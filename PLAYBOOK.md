# Rendering and upload playbook (proven on video HAx7RMzIBfE)
- Media work runs in the Composio remote workbench (the session container cannot reach Pexels/CDNs). It restarts often: one self-contained build.py, run with nohup + nice -n 19, ffmpeg -threads 2 (pip install imageio-ffmpeg).
- Per scene: trim 5 s, fps 30, scale/crop 1080x1920, eq=brightness=-0.06:saturation=0.9, text PNG overlay (Pillow + raqm, direction=rtl, language=he, Heebo font), fade in 0.3 s / out 4.2 s, libx264 veryfast crf 18.
- Merge pairwise with xfade 0.5 s (one big xfade graph gets OOM-killed). Music: atrim to length, afade in 1.5 / out 3, loudnorm I=-14 TP=-1.5, AAC.
- Upload file: crf 22, maxrate 5M, bufsize 10M, high@4.1, 30 fps, AAC 160k, faststart (~20 MB). Use YOUTUBE_MULTIPART_UPLOAD_VIDEO with privacyStatus=unlisted, madeForKids=false.
- Verify with YOUTUBE_GET_VIDEO_DETAILS_BATCH (processingDetails/status) until processingStatus=succeeded before telling anyone it is uploaded. A failed upload stays as "Deleted video": never retry blindly, never delete without approval.
- Record in state/history.json: id, date, title, theme, clips, music job, review scores.
