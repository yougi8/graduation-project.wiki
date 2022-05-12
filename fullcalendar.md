# Fullcalendar    
![calendar](https://user-images.githubusercontent.com/51251702/167860016-56d4a285-d325-45e8-97a8-258056d65cee.JPG)   
Fullcalendar is an open source library based on JavaScript, so that you can easily implement calendars, schedulers, etc.   
(Most used library)  
[Download](https://fullcalendar.io/) 

* **Free version** - monthly, weekly, yearly, list view ...   
* **Paid license(Fullcalendar Schedular)** - resource name &event management schedular   

# Set library   
**3 Methods**   : `npm install / package download / CDN`   
Choose one.   

> 1. npm install   

```    
npm install fullcalendar   
```   

> 2. package download   
link : https://fullcalendar.io/docs/initialize-globals  

> 3. CDN   
link : https://fullcalendar.io/docs/initialize-globals    


### Then write the following initialization code:   

```   
<!DOCTYPE html>
<html lang='en'>
  <head>
    <meta charset='utf-8' />
    <link href='fullcalendar/main.css' rel='stylesheet' />
    <script src='fullcalendar/main.js'></script>
    <script>

      document.addEventListener('DOMContentLoaded', function() {
        var calendarEl = document.getElementById('calendar');
        var calendar = new FullCalendar.Calendar(calendarEl, {
          initialView: 'dayGridMonth'
        });
        calendar.render();
      });

    </script>
  </head>
  <body>
    <div id='calendar'></div>
  </body>
</html>   
```   


# Record exercise   
![mydiary](https://user-images.githubusercontent.com/51251702/168014044-3b51a325-0533-4fe0-8606-95385d13e134.png)   



