# 🚗 Vehicle Detection & Counting with YOLOv11

This project detects and counts vehicles in a video feed using **YOLOv11** (pre-trained on the COCO dataset). It tracks vehicles across frames and counts them **only when they cross a defined horizontal line in one direction**, within a specified X-axis range.

## 📌 Features
- ✅ **YOLOv11 vehicle detection** (Cars, Motorcycles, Buses, Trucks)
- ✅ **Object tracking** with persistent IDs
- ✅ **One-direction counting** (e.g., moving downward only)
- ✅ **Lane filtering** using an X-axis range (200px to 750px)
- ✅ **Class-wise counting**
- ✅ **Real-time video display** with bounding boxes, IDs, confidence, and counters
