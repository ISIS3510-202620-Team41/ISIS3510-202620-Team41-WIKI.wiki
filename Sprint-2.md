# Sprint 2 - Weeks 20/09/2026 - 03/10/2026

## BQ Questions


BQ | Type | Analytics Engine Owner |
-- | -- | -- |
Is the average loading time of the app less than 1 second? | Type 1 | Tomas |
Which screen or app component has the highest crash rate? | Type 1 | Juan Sebastian |
What is the proportion of recommended activities that are selected by students during their available free time windows? | Type 2 | Martin |
Which of the recommended categories is most frequently selected during the different free time durations? | Type 2 | Sebastian |
What percentage of active users use the Friend Availability feature to create or join a plan? | Type 3 | Alejandra |

## Implemented Features
| Issue | Feature | Kotlin owner | Flutter owner | Backend owner |
|------|---------|--------------|---------------|--------|
| #11 | Add Profile Picture Camera | Sebastian | Alejandra | Tomas |
| #12 | Track Recommended Activities Selected During Free Time | Martin | Juan Sebastian | Tomas |
| #13 | Recommend Activities by Nearby Meeting Point | Martin | Alejandra | Tomas |
| #14 | Recommend Activities Based on User Preferences | Martin | Alejandra | Tomas |
| #15 | Add Login Authentication | Sebastian | Juan Sebastian | Tomas |
| #16 | Sync with External Calendars | Martin | Juan Sebastian | Tomas |

## Analytics Pipeline
We built the analytics engine as a separated services in order to measures the app without slowing down the app or breaking it. The different event comes from small events, where then they are stored and proccessed in order to answer the five business questions selected.

The information is split if the backend arleady knows the information such as recommendations and joins and the rest is sent by the phones such as loading time, screens and crashes. Then after some verifications its stored in a SQLite database (in this case it was chosen because it need no setup and its size its enough for our case. It is important to note that every evento has a unique id, so a retry never counts twice, and also every evento carries a user id so we can count real users instead of raw clicks/taps. Each metric lives in its own small file, so we can add or change one. Finally the results are read by the dashboard and showed in the different charts for the team to see in one place.

<img width="1200" height="500" alt="Analytics_pipeline" src="https://github.com/user-attachments/assets/ed0bc688-76dc-42bc-a609-674f090664b1" />

[AnalyticsPipeline.html](https://github.com/user-attachments/files/32991050/Analytics.Engine.html)

## Architectural design
We built the analytics engine as a separated services in order to measures the app without slowing down the app or breaking it. The different event comes from small events, where then they are stored and proccessed in order to answer the five business questions selected.

The information is split if the backend arleady knows the information such as recommendations and joins and the rest is sent by the phones such as loading time, screens and crashes. Then after some verifications its stored in a SQLite database (in this case it was chosen because it need no setup and its size its enough for our case. It is important to note that every evento has a unique id, so a retry never counts twice, and also every evento carries a user id so we can count real users instead of raw clicks/taps. Each metric lives in its own small file, so we can add or change one. Finally the results are read by the dashboard and showed in the different charts for the team to see in one place.

<img width="1200" height="700" alt="component-diagram drawio" src="https://github.com/user-attachments/assets/ce126b84-0f5e-46d4-9523-eb2bd02420d8" />

[ComponentsDiagram.html](https://github.com/user-attachments/files/32993881/component-diagram.drawio.html)

## Ethics Video
As GitHub has a strict policy when uploading files larger than 10mb to a wiki page, we decided to upload the video to YouTube to allow the examinators to review the video easily. However, we will also provide a download link to prove this video wasn't modified after the deadline of the Sprint 2 deliverable.

- [See Ethics Video in YouTube](https://youtu.be/7PJkcpmzVG8)
- [Download Video](https://raw.githubusercontent.com/ISIS3510-202620-Team41/ISIS3510-202620-Team41-WIKI/main/EthicsVideo2-Team41%20Compressed.mp4)