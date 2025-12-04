# Desktop Task Aid Wiki

## Project Summary
Desktop Task Aid is a productivity application designed to support users with ADHD or other attention disorders. It provides interactive desktop-based reminders and visual cues to help users manage tasks and deadlines more effectively. The application integrates with calendar systems and uses an on-screen helper to draw attention to upcoming tasks.

---

## Team Member Contributions

| Team Member      | Contributions                                                                 |Estimated Hours Per Week|
|------------------|-------------------------------------------------------------------------------|------|
| Pierre Allard    | Visual helper design, Visual Studio project setup                             | 7hrs    |
| Taha Talha       | Backend logic, data storage (JSON)                                            | 6hrs    |
| Yassine Chaouch  | UI layout design, UI interaction features                                     | 6hrs    |


---
## Issues Considered and Resolved

- Data Persistence Consistency: Saving and loading task data to and from local JSON files had to be handled carefully to prevent duplication or data loss.
- Mouse-Following Helper Overlap: Keeping the visual helper consistently on top of other windows without interrupting the user experience involved managing window layering and focus issues in WPF. Additionally, having a window overlay the entire screen while transparent, and keying out the background of a .png file gave many difficulties. Using the wrong method of transparency or image drawing would result in static images and screens covered in black.

---
## First Semester Progress

We achieved approximately **30% completion** of the core features. This includes:
- A working prototype of the desktop application
- A task list with local JSON storage 
- A basic visual helper that follows the mouse
- Initial UI layout and settings panel

Our goals for semester one were **all done**, with solid technical proof of concept demonstrated and essential project infrastructure in place.

---

## Plan for the Second Semester

In the second semester, we plan to complete the remaining core features and polish the overall user experience. This includes improving the UI for better accessibility and visual consistency, finalizing the settings panel to allow user customization, and completing the timer functionality to alert users of approaching deadlines. The mouse-following visual helper will be enhanced with smoother animations and more engaging behavior, and the calendar integration will be finalized starting with Google Calendar.


