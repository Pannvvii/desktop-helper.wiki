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
- Midnight task reminders: When tasks were due just past midnight, since it was a new day the helper would not remind of them being due in an hour or 10 minutes. This was solved by reworking reminder logic to scan for the next day within the longer reminder window (1 hour) in addition to current day.

---
## First Semester Progress

We achieved approximately **30% completion** of the core features. This includes:
- A working prototype of the desktop application
- A task list with local JSON storage 
- A basic visual helper that follows the mouse
- Initial UI layout and settings panel

Our goals for semester one were **all done**, with solid technical proof of concept demonstrated and essential project infrastructure in place.

---

## Second Semester Progress

We achieved approximately **100% completion** of the core features. This includes:
- The desktop application with modern UI fully installable
- A task list with local JSON storage and Google calendar integration
- A visual helper that notifies regarding task due dates
- Settings menu, dark mode, and focus modes functional

Our goals for semester two were **all done**, with the final product coming together as expected.



