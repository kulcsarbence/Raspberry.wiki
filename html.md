A fejlesztői dokumentáció ezen része a webes menedzselésre szolgáló weblap leírását tartalmazza. A projekt ezen kódrésze sok helyen elég egyértelmű és szándékosan azzal a céllal készült ilyen egyszerűre, hogy ezzel is biztassuk a felhasználót a saját implementációjának elkészítésére így mindenki az általunk lefektetett keretek felhasználva a saját szája ízére szabhatja.
A kódrész 6 fájlból áll mely mindegyike főleg csak egy-egy dolog elvégzésére szolgál. Ezek közül is az első az `add.php`. Itt kód egyetlen feladata az sql adatbázissal való kapcsolat felvétel és egy kapott UID kód beillesztése, melyet a webes felületről olvastunk be.
```php
<?php
$servername = "localhost";
$username = "bence";
$password = "benc1e";
$dbname = "db";
$tester = $_POST['cardnumber'];
if(!preg_match('/[0-9]{1,3}[,][0-9]{1,3}[,][0-9]{1,3}[,][0-9]{1,3}[,][0-9]{1,3}/', $tester)){
	echo "No match";
}else{
$conn = mysqli_connect($servername, $username, $password, $dbname);
if (!$conn) {
	    die("Connection failed: " . mysqli_connect_error());
}
$num = $_POST['cardnumber'];
$sql = "INSERT INTO parking (cardnumber) VALUES ('$num')";
mysqli_query($conn, $sql);
mysqli_close($conn);
}
header ('Location: index.php');
die();
?>
```
A következő fájl a `delete.php`, ez szimplán az előző ellentettje. A webes felületről beolvasott ID számsort kitörli az adatbázisból (a magas fokú hasonlóság miatt, itt csak az előzőhöz eltérő sorokat tüntetjük fel).
```php
$num = $_POST['id'];
$sql = "DELETE FROM parking WHERE id = $num";
```
Az `index.html` és a `main.css` a kód azon része mely összefogja az egészet. Ezek egy szándékosan egyszerű webes felületet adnak, mely inkább sémának tekintendő mint tényleges, végleges implementációnak (ezért és a kód hosszára való tekintettel itt nem tüntetjük fel a teljes kódsort. De ez megtekinthető a repository fájl szekciójában!).
```html
<?php include ('prog.php'); ?>
<h2>Currently parked cards</h2>
<?php include ('prog2.php'); ?>
<h3>Add Card Number Separated By Commas</h3>
<form action="add.php" method="POST">
    <input type="text" name="cardnumber" pattern="[0-9]{1,3}[,][0-9]{1,3}[,][0-9]{1,3}[,][0-9]{1,3}[,][0-9]{1,3}" id="cardnumber" value=""><br>
    <input type="submit">
</form>
<h3>Delete Card By ID</h3>
<form action="delete.php" method="POST">
    <input type="text" name="id" id="id" pattern="[0-9]{1,}" value=""><br>
    <input type="submit">
</form>
```
És végül már csak a `prog.php` és a `prog2.php` maradt hátra. Ezek a parkolt és elfogadott kártya UID-k táblázatos kiírására szolgálnak.
```php
<?php
$con=mysqli_connect("localhost","bence","benc1e","db2");
 if (mysqli_connect_errno())
 {
 echo "Failed to connect to MySQL: " . mysqli_connect_error();
 }
 $result = mysqli_query($con,"SELECT * FROM parked");
 echo "<table class='zui-table'>
<thead>
 <tr>
 <th>ID</th>
 <th>Card Number</th>
 </tr></thead><tbody>";
 while($row = mysqli_fetch_array($result))
 {
 echo "<tr>";
 echo "<td>" . $row['id'] . "</td>";
 echo "<td>" . $row['cardnumber'] . "</td>";
 echo "</tr></tbody>";
 }
 echo "</table>";
 mysqli_close($con);
 ?>
```