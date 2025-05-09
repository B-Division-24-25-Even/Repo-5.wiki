<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Smart Parking - Team 5</title>
  <style>
    body {
      font-family: Arial, sans-serif;
    }
    .header {
      background-color: yellow;
      text-align: center;
      font-weight: bold;
      font-size: 24px;
      padding: 10px;
    }
    table {
      border-collapse: collapse;
      width: 100%;
      margin-top: 20px;
    }
    th, td {
      border: 1px solid #000;
      padding: 8px;
      text-align: center;
    }
    .activity {
      background-color: #e6b8af;
      font-weight: bold;
      text-align: center;
      font-size: 20px;
      padding: 10px;
    }
    .function-header {
      background-color: #f9cb9c;
      font-weight: bold;
    }
    .chart-header {
      background-color: #c9daf8;
      font-weight: bold;
    }
  </style>
</head>
<body>

  <div class="header">TEAM Number - 5</div>

  <div class="activity">Activity 1</div>
  <table>
    <tr class="function-header">
      <th>TEAM5</th>
      <th>Functions from User Perspective</th>
      <th>Functions from Designer Perspective</th>
    </tr>
    <tr><td>1</td><td>Parking the cars</td><td>Load management</td></tr>
    <tr><td>2</td><td></td><td>Sensing of the car</td></tr>
    <tr><td>3</td><td></td><td>Displaying the number of available parking slots</td></tr>
    <tr><td>4</td><td></td><td>Navigating the cars</td></tr>
    <tr><td>5</td><td></td><td>Lifting the cars</td></tr>
    <tr><td>6</td><td></td><td>Alarm sensors for emergency situations</td></tr>
  </table>

  <div class="activity">Concept Design</div>
  <table>
    <tr class="chart-header">
      <th>Serial No.</th>
      <th>Subfunctions</th>
      <th>Concept 1</th>
      <th>Concept 2</th>
      <th>Concept 3</th>
      <th>Concept 4</th>
    </tr>
    <tr>
      <td>1</td><td>Sensing</td><td>IR Sensor</td><td>Ultrasonic Sensor</td><td>IR Sensor</td><td>Camera Sensor</td>
    </tr>
    <tr>
      <td>2</td><td>Availability</td><td>Ultrasonic Sensor</td><td>Camera Sensor</td><td>Camera Sensor</td><td>Radar Sensor</td>
    </tr>
    <tr>
      <td>3</td><td>Lifting</td><td>Hydraulic Pump</td><td>Load Sensor</td><td>Hydraulic Pump</td><td>Hydraulic Pump</td>
    </tr>
    <tr>
      <td>4</td><td>Navigating</td><td>Conveyor Belt</td><td>Manually</td><td>Ultrasonic Sensor</td><td>Conveyor Belt</td>
    </tr>
  </table>

</body>
</html>