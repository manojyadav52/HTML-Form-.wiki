<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="shortcut icon" href="msfda logo.jpeg" type="image/x-icon">
    <link rel="stylesheet" href="ex.css">

</head>
<body>
    <form>
        <table align="center" bgcolor="brown">
            
            <h1>Registration Form</h1>
            <tr>
                <td>First Name:</td>
                <td>
                    <input type="text" name="fname" placeholder="Enter your first name">
                </td>
            </tr>
           
            <tr>
                <td>Last Name:</td>
                <td>
                    <input type="text" name="lname" placeholder="Enter your Last name">
                </td>
            </tr>
            
            <tr>
                <td>Father Name:</td>
                <td>
                    <input type="text" name="fname" placeholder="Enter your Father name">

                </td>
            </tr>
            
            <tr>
                <td>Mother Name:</td>
                <td>
                    <input type="text" name="fname" placeholder="Enter your Mother name">
                </td>
            </tr>
            
            <tr>
                <td>Date of Birth:</td>
                <td>
                    <input type="dob" name="fname" placeholder="Enter your D.o.b name">
                </td>
            </tr>
            
            <tr>
                <td>Choose Resume:</td>
                <td>
                    <input type="file" name="fname" placeholder="Resume">
                </td>
            </tr>
            
            <tr>
                <td>Select State:</td>
                <td>
                   <select name="select your state">
                    <option>Maharashtra</option>
                    <option>Madhya pradesh</option>
                    <option>karnataka</option>
                    <option>Andhra pradesh</option>
                    <option>Chhatisgardh</option>

                   </select>
                </td>
            </tr>
          
            <tr>
                <td>Your Skills:</td>
                <td>
                    <input type="checkbox" name="skill">java
                    <input type="checkbox" name="skill">Advance java
                    <input type="checkbox" name="skill">HTML
                    <input type="checkbox" name="skill">Ruby onrels
                    <input type="checkbox" name="skill">python
                    <input type="checkbox" name="skill">MySql
                    <input type="checkbox" name="skill">MongoDB
                </td>
            </tr>
            <tr>
                <td>Gender</td>
                <td>
                    <input type="radio" name="gen" value="male">male
                    <input type="radio" name="gen" value="female">female
                    <input type="radio" name="gen" value="other">other
                </td>
            </tr>
            <tr>
                <td>
                    <input type="submit" name="sub" name="Registration" id="btn">
                    <input type="reset" name="reset" value="cancel" id="can">
                </td>
            </tr>
        
        </table>
    </form>
    
</body>
</html>