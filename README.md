
# 🕵️‍♂️ SQL Murder Mystery Investigation

## 📌 Project Overview 
A murder occurred in **SQL City** on **January 15, 2018**. As a digital detective, I used SQL to navigate through a complex database of crime reports, witness testimonies, gym check-ins, and vehicle registrations to identify the killer and the mastermind behind the crime.

## 🏗️ Database Schema & Architecture 
To solve the mystery, I mapped out the following relational connections to navigate the database:
* The Identity Hub (person): This is the central table. I used the id (Primary Key) to link suspects to their interview transcripts and facebook_event_checkin records.
* The Paper Trail (drivers_license): I linked this to the person table via the license_id to match physical descriptions and vehicle plate numbers to names.
* The Membership Link (get_fit_now_member): By connecting person_id to the gym's membership database, I was able to filter suspects who were active "Gold" members at the time of the crime.
* The investigation involved querying a database with multiple interconnected tables, including:
   * `crime_scene_report`
   * `person`
   * `drivers_license`
   * `facebook_event_checkin`
   * `get_fit_now_member` & `get_fit_now_check_in`
<img width="960" height="402" alt="Screenshot 2026-03-18 103224" src="https://github.com/user-attachments/assets/e79ac272-abcc-49ac-b304-e003b896bcce" />

---

## 🔍 The Investigation Trail

### Step 1: The Initial Report
I began by looking for the crime scene report for the date and city provided.

```sql
SELECT * FROM crime_scene_report
WHERE date = 20180115
AND type = 'murder'
AND city = 'SQL City';
```

<img width="970" height="318" alt="Screenshot 2026-03-20 095956" src="https://github.com/user-attachments/assets/93a39a92-42fb-444a-9976-7db56ac5f249" />

The crime scene report lead me to two specific witnesses. I needed to find their person_id to check their recorded interviews. So now to find the first witness. I found the last house (highest address number) on Northwestern Dr by using the query below.
```sql
-- First Witness
SELECT * FROM person
WHERE address_street_name = 'Northwestern Dr' ORDER BY address_number DESC limit 1 ;
```
<img width="997" height="385" alt="Screenshot 2026-03-18 112631" src="https://github.com/user-attachments/assets/7d7db85b-c8c2-4ee8-82e3-106ce201d36a" />

Once I discovered that Morty lived in the last house, I started looking for the second witness using this query.
```sql
-- Second Witness
SELECT * FROM person
WHERE address_street_name = 'Franklin Ave' AND name like 'Annabel%';
```
<img width="815" height="360" alt="Screenshot 2026-03-18 112756" src="https://github.com/user-attachments/assets/33d53261-4e42-4682-8956-79b4b39b99e6" />

The search continues after gathering their testimonies. While this took some time, whe dealing with a nurder case its best to be efficient. In doing so its best to use a JOIN query such as the one below.

```sql
-- With JOIN query
SELECT p.name, i.transcript
FROM interview i
JOIN person p
ON i.person_id = p.id
WHERE i.person_id = '14887' OR i.person_id = '16371';
```
<img width="1097" height="673" alt="Screenshot 2026-03-18 113756" src="https://github.com/user-attachments/assets/f5f74d95-0c4a-46d0-8314-70bf931b64e8" />


To link the witnesses to their statements, I performed a JOIN between the person and interview tables.
  * Primary Key: The id in the person table uniquely identifies every citizen.
  * Foreign Key: The person_id in the interview table 'points back' to the person's unique ID.

<img width="405" height="147" alt="Screenshot 2026-03-24 100400" src="https://github.com/user-attachments/assets/37e0b5d9-07bc-44ab-bdbb-51e761555d2c" />


By matching these two keys, I was able to see that Person ID 14887 is Morty Schapiro and read exactly what he told the police.

As shown below, the id from the person table matches the person_id in the interview table, allowing us to link these specific transcripts to our suspects.


			
					
					




<table style="width:50%">
   <tr> <th style="width:100%">person</th> </tr>
  <tr>
    <th>id</th>
    <th>name</th>
    <th>license_id</th>
    <th>address_number</th>
    <th>address_street_name</th>
    <th>ssn</th>
  </tr>
  <tr>
    <td>10007</td>
    <td>Kourtney Calderwood</td>
    <td>861794</td>
    <td>2791</td>
    <td>Gustavus Blvd	</td>
    <td>477972044</td>
  </tr>
  <tr>
    <td>10010</td>
    <td>Muoi Cary</td>
    <td>385336</td>
    <td>741</td>
    <td>Northwestern Dr</td>
    <td>828638512</td>
  </tr>
  <tr>
    <td>14887</td>
    <td>Morty Schapiro</td>
    <td>118009</td>
    <td>4919</td>
    <td>Northwestern Dr</td>
    <td>111564949</td>
  </tr>
  <tr>
    <td>16371</td>
    <td>Annabel Miller</td>
    <td>490173</td>
    <td>103</td>
    <td>Franklin Ave</td>
    <td>318771143</td>
  </tr>
</table>

<table style="width:50%">
   <tr> <th style="width:100%">interview</th> </tr>
  <tr>
    <th>person_id</th>
    <th>transcript</th>
  </tr>
  <tr>
    <td>14887</td>
    <td>I heard a gunshot and then saw a man run out. He had a "Get Fit Now Gym" bag. The membership number on the bag started with "48Z". Only gold members have those bags. The man got into a car with a plate that included "H42W".</td>
  </tr>
  <tr>
    <td>16371</td>
    <td>I saw the murder happen, and I recognized the killer from my gym when I was working out last week on January the 9th.</td>
  </tr>
</table>


To link the testimonies to the witnesses, I used a JOIN query. To keep the code clean and efficient, I assigned Aliases to the tables: interview as i and person as p.

Using aliases is a best practice that allows the query to explicitly reference which table a column belongs to (e.g., p.name vs i.transcript). This prevents column ambiguity and makes the SQL query much easier to read.
```sql
-- With JOIN query
SELECT i.person_id, p.name, i.transcript
FROM interview i
JOIN person p
ON i.person_id = p.id
WHERE i.person_id = '14887' OR i.person_id = '16371';
```
<img width="997" height="521" alt="Screenshot 2026-03-19 112851" src="https://github.com/user-attachments/assets/326d70a8-bcbb-4760-be91-3a5b1c8388ff" />

<img width="859" height="400" alt="Screenshot 2026-03-19 121946" src="https://github.com/user-attachments/assets/f6a703e4-d718-42b0-b81f-953baa5cf626" />

<img width="640" height="452" alt="Screenshot 2026-03-19 122411" src="https://github.com/user-attachments/assets/6ebb14fb-8799-4dc3-bb5c-5387395e9d06" />

<img width="982" height="434" alt="Screenshot 2026-03-19 131639" src="https://github.com/user-attachments/assets/5e13f1d2-317f-4fed-bd9a-5d51011e3a10" />


