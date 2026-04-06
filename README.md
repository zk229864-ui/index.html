#<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Teacher Attendance App</title>
    <style>
        body { font-family: Arial, sans-serif; background-color: #f4f4f9; margin: 0; padding: 20px; }
        .container { max-width: 400px; margin: auto; background: white; padding: 20px; border-radius: 15px; box-shadow: 0 4px 8px rgba(0,0,0,0.1); }
        h2 { text-align: center; color: #333; }
        .date { text-align: center; font-weight: bold; margin-bottom: 20px; color: #666; }
        .student-row { display: flex; justify-content: space-between; align-items: center; padding: 10px 0; border-bottom: 1px solid #eee; }
        .student-name { font-size: 18px; }
        input[type="checkbox"] { transform: scale(1.5); }
        button { width: 100%; padding: 15px; background-color: #28a745; color: white; border: none; border-radius: 8px; font-size: 18px; cursor: pointer; margin-top: 20px; }
        button:active { background-color: #218838; }
        #summary { margin-top: 20px; padding: 10px; display: none; background: #e9ecef; border-radius: 8px; }
    </style>
</head>
<body>

<div class="container">
    <h2>Student Attendance</h2>
    <div class="date" id="currentDate"></div>

    <div id="studentList">
        <div class="student-row">
            <span class="student-name">Amit Kumar</span>
            <input type="checkbox" class="attendance-check">
        </div>
        <div class="student-row">
            <span class="student-name">Rahul Singh</span>
            <input type="checkbox" class="attendance-check">
        </div>
        <div class="student-row">
            <span class="student-name">Priya Sharma</span>
            <input type="checkbox" class="attendance-check">
        </div>
        <div class="student-row">
            <span class="student-name">Sonia Verma</span>
            <input type="checkbox" class="attendance-check">
        </div>
    </div>

    <button onclick="submitAttendance()">Attendance Lagayein</button>

    <div id="summary"></div>
</div>

<script>
    // Aaj ki date dikhane ke liye
    const d = new Date();
    document.getElementById("currentDate").innerText = "Date: " + d.toLocaleDateString();

    function submitAttendance() {
        const checkboxes = document.querySelectorAll('.attendance-check');
        const names = document.querySelectorAll('.student-name');
        let presentCount = 0;
        let total = checkboxes.length;

        checkboxes.forEach((cb) => {
            if (cb.checked) presentCount++;
        });

        const summaryDiv = document.getElementById('summary');
        summaryDiv.style.display = 'block';
        summaryDiv.innerHTML = `<strong>Result:</strong><br>Total Students: ${total}<br>Present: ${presentCount}<br>Absent: ${total - presentCount}`;
        
        alert("Attendance Save ho gayi hai!");
    }
</script>

</body>
</html>
 index.html
