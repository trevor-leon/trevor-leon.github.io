---
layout: post
title: "Walk-Ins App"
---

I created a simple walk-in appointment app in C#/MAUI as a hobby project. The user inputs their name and email to join a queue for a walk-in appointment. This data is stored in a database and managed by a back-end service to simulate the queue progressing.

<img width="250" height="518" alt="Walkins1" src="https://github.com/user-attachments/assets/e3946485-3ff0-475e-8478-bed6bb32edd1" /> <img width="251" height="192" alt="Walkins2-edit" src="https://github.com/user-attachments/assets/cdc06770-add8-4fa8-a771-fe1660c9974e" />

Here, the data was stored and is visible in SQL Server Management Studio. If the user is first in line, they are notified to check in since they are next.

<img width="748" height="284" alt="Walkins3-edit" src="https://github.com/user-attachments/assets/687c18b7-c53c-4ed4-8328-eaedec9232e7" />

If another user tries to check in, they are shown their position and wait time as expected:

<img width="254" height="230" alt="Walkins4" src="https://github.com/user-attachments/assets/98bb60f0-ea36-4dfb-89e0-d5ae7b84d7c9" />

Wait time was simply calculated as (people in line * 15) minutes and dynamically changes to <em>x</em> hour(s) <em>y</em> minutes format:

    string message = hours > 0
        ? $"Estimated Wait Time: {hours} {(hours == 1 ? "hour" : "hours")} and {minutes} minutes\n"
        : $"Estimated Wait Time: {minutes} minutes\n";

The user can press the refresh button to update the queue. There is also a settings page accessible from the Navigation menu that isn't currently used:

<img width="255" height="311" alt="Walkins5" src="https://github.com/user-attachments/assets/8e959327-a465-4434-87b3-a7b006022f08" />
