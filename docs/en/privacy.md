# Privacy

[Back to the main page](../../README.md)

Date: January 1, 2027

PrintStress calculates on your computer. It collects no personal data, needs no account, shows no ads and keeps no statistics.

**Your files.** The program touches only the files you open or choose to save. Their contents stay on your computer; the author does not receive them.

**Internet.** After the start and every 6 hours the program asks GitHub for the number of the latest version. It sends nothing about you or your files, but GitHub, like any website, sees your IP address: [GitHub privacy statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement). You can turn this off in the settings. The version from Microsoft Store does not make this request. If WebView2 is missing, the installer downloads it from Microsoft, but only with your consent. Links in the program open in your browser only when you click them.

**Reports.** "Report a problem" and "A part broke" open a form on GitHub with the version of the program and, for a problem, the version of Windows. Nothing is sent until you submit it. What you submit is public.

**What is stored.** In the folder `%LocalAppData%\PrintStress` (for the Microsoft Store version, in the app data folder): your plastics with test results, the settings, the error log, and service files of the window. A `.printstress` file contains the original G-code and the plastics used: remember this when you send it to others.

**Errors in the program.** After a failure the program writes a report to `errors.log` in the same folder: the time, the versions of the program and Windows, and the place in the code where the error happened. It does not contain the names or contents of your files. Old entries are removed when the file grows to 256 KB. The program does not send the report: you can copy it and add it to your message.

**How to delete it.** Delete that folder. The installer asks about it when you remove the program; the Microsoft Store version removes its data itself.

**Microsoft components.** The window is shown by Microsoft Edge WebView2, a part of Windows. Its crash reports and address checks are turned off by the program. Other diagnostics follow the Windows settings: [Microsoft privacy statement](https://privacy.microsoft.com/privacystatement).

**Changes.** If the program starts to handle data differently, this page will change before that version is released.

**Contact.** [GitHub Issues](https://github.com/TiDaGo/PrintStress/issues)
