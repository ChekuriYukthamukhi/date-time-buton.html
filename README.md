<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>time date</title>
</head>
<body>
    <h3>date time button</h3>
    <input type="date" id="datePicker" name="datePicker"><br><br>
    <input type="time" id="timePicker" name="timePicker"><br><br>
    <input type="button" value="Show Date and Time"><br><br>
    <button type="button" onclick="alert('Date: ' + document.getElementById('datePicker').value + '\nTime: ' + document.getElementById('timePicker').value)">Show Date and Time</button>
    <br><br>
    <button type="button" onclick="document.getElementById('datePicker').value = new Date().toISOString().split('T')[0]; document.getElementById('timePicker').value = new Date().toTimeString().split(' ')[0];">Set Current Date and Time</button>
    <br><br>
    <button type="button" onclick="document.getElementById('datePicker').value = ''; document.getElementById('timePicker').value = '';">Clear Date and Time</button>
            
</body>
</html>
