<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Login | Form </title>
    <link rel="shortcut icon" href="msfda logo.jpeg" type="image/x-icon">
    <link rel="stylesheet" href="ex.css">
</head>
<body bgcolor="">
    <form action="" method="get" align="center" bgcolor="blue">
        
       <h1>Registration Form </h1>
        
        <tr>
            <td>First Name:</td>
            <td>
                <input type="text" name="fname" placeholder="Enter your first name">
            </td>
        </tr>
        <br><br>
        <tr>
            <td>Last Name:</td>
            <td>
                <input type="text" name="fname" placeholder="Enter your Lastname">
            </td>
        </tr>
        <br><br>
        <tr>
            <td>Father name:</td>
            <td>
                <input type="text" name="fname" placeholder="Enter your Father name">
            </td>
        </tr>
        <br><br>
        <tr>
            <td>Mother Name:</td>
            <td>
                <input type="text" name="fname" placeholder="Enter your Mother name">
            </td>
        </tr>
        <br><br>
        <tr>
            <td>Address:</td>
            <td>
                <input type="message" name="Message" placeholder="Enter Your Address">
            </td>
        </tr>
        <br><br>
        <tr>
            <td>Gender</td>
            <td>
                <input type="radio" name="gen" value="male">Male
                <input type="radio" name="gen" value="female">Female
                <input type="radio" name="gen" value="other">Other
            </td>
        </tr>
        <br><br>
        <tr>
            <td>Skills</td>
            <td>
                <input type="checkbox" name="skill" value="java">java
                <input type="checkbox" name="skill" value="adv java">Advance java
                <input type="checkbox" name="skill" value="html">html
                <input type="checkbox" name="skill" value="css">CSS
                <input type="checkbox" name="skill" value="javascript">java Script
                <input type="checkbox" name="skill" value="React js">React js
                <input type="checkbox" name="skill" value="Mysql">MYSQL

               
            </td>
        </tr>
        <br><br>
        <tr>
            <td>Resume</td>
            <td>
                <input type="file" name="resume" value="resume">
            </td>
        </tr>
        <br><br>
        <tr>
            <td>City</td>
            <select name="city">
                <option>Pune</option>
                <option>mumbai</option>
                <option>nagpur</option>
                <option>Amarawati</option>
                <option>Ratanagiri</option>
                <option>nanded</option>
            </select>
            <br><br>
        </tr>
        <tr>
            <th><input type="submit" name="btn" value="Registion"></th>
            <th><input type="reset" name="reset" value="reset"></th>
        </tr>

    
    </form>
    
</body>
</html>
