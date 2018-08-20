Welcome to the stt_kdb_db wiki!

This is a personal project that I am working on to provide a better database for Star Trek Timelines information including character strength as they level and gain stars, along with the best place to farm for gear. The data for this project is coming from two places, my personal database that I have been collecting data from missions since September 2017, and the StarTrek Timelines wikia. I am leveraging python and lxml to parse through the webpages to pull out the relevant information and I am using gspread to pull data out of my spreadsheets. I am storing all the data in kdb+ tables, by writing the data to q files using Jinja2. I am using kdb+ as the database software because I am a kdb+ consultant and wanted to work on a project that had some meaning to me.

I am also working on an HTML interface for the data using JavaScript as the driving force. I am very new to JS so that part of the project will take longer to develop.

It is my hope that one day I can integrate what I have built here with [IAmPicards Crew Management application](https://github.com/IAmPicard/StarTrekTimelinesSpreadsheet)   