# Acceptance Test Case #1 - Restaurant adds a meal to the platform
<div class="ritz grid-container" dir="ltr">

<table class="waffle" cellspacing="0" cellpadding="0">

<thead>

<tr>

<th class="row-header freezebar-origin-ltr"></th>

<th id="0C0" style="width:158px;" class="column-headers-background">A</th>

<th id="0C1" style="width:195px;" class="column-headers-background">B</th>

<th id="0C2" style="width:176px;" class="column-headers-background">C</th>

<th id="0C3" style="width:265px;" class="column-headers-background">D</th>

<th id="0C4" style="width:335px;" class="column-headers-background">E</th>

<th id="0C5" style="width:252px;" class="column-headers-background">F</th>

<th id="0C6" style="width:196px;" class="column-headers-background">G</th>

<th id="0C7" style="width:143px;" class="column-headers-background">H</th>

<th id="0C8" style="width:220px;" class="column-headers-background">I</th>

</tr>

</thead>

<tbody>

<tr style="height: 20px">

<th id="0R0" style="height: 20px;" class="row-headers-background">

<div class="row-header-wrapper" style="line-height: 20px">1</div>

</th>

<td class="s0" dir="ltr">Test Scenario</td>

<td class="s1" dir="ltr">Test Case</td>

<td class="s2" dir="ltr">Pre Conditions</td>

<td class="s2" dir="ltr">Test Steps</td>

<td class="s2" dir="ltr">Test Data</td>

<td class="s2" dir="ltr">Expected Result</td>

<td class="s2" dir="ltr">Actual Results</td>

<td class="s2" dir="ltr">Pass/Fail</td>

<td class="s2" dir="ltr">Post Conditions</td>

</tr>

<tr style="height: 20px">

<th id="0R1" style="height: 20px;" class="row-headers-background">

<div class="row-header-wrapper" style="line-height: 20px">2</div>

</th>

<td class="s3" dir="ltr" rowspan="5">#1 - Restaurant adds meal</td>

<td class="s4" dir="ltr" rowspan="5">Restaurant adds a meal to the platform</td>

<td class="s4" dir="ltr" rowspan="5">- Activated account - Logged in</td>

<td class="s4" dir="ltr" rowspan="5">1\. Navigate to the meals tab 2\. Click on the add meal button 3\. Insert necessary data 4\. Click on the save button</td>

<td class="s4" dir="ltr" rowspan="5">name: Costeleta grelhada com esparguete Type: meat kcal: 1234 lipids: 123 saturated:1 sugar: 1 salt: 1 hydrates: 888</td>

<td class="s4" dir="ltr" rowspan="5">Meal added with success</td>

<td class="s4" dir="ltr" rowspan="5">Meal added</td>

<td class="s5" dir="ltr" rowspan="5">Pass</td>

<td class="s4" dir="ltr" rowspan="5">Meal stored on the database</td>

</tr>

<tr style="height: 20px">

<th id="0R2" style="height: 20px;" class="row-headers-background">

<div class="row-header-wrapper" style="line-height: 20px">3</div>

</th>

</tr>

<tr style="height: 20px">

<th id="0R3" style="height: 20px;" class="row-headers-background">

<div class="row-header-wrapper" style="line-height: 20px">4</div>

</th>

</tr>

<tr style="height: 20px">

<th id="0R4" style="height: 20px;" class="row-headers-background">

<div class="row-header-wrapper" style="line-height: 20px">5</div>

</th>

</tr>

<tr style="height: 97px">

<th id="0R5" style="height: 97px;" class="row-headers-background">

<div class="row-header-wrapper" style="line-height: 97px">6</div>

</th>

</tr>

</tbody>

</table>

</div>

# UI MOCKUP
<!-- Add here the image with the mock -->
![US01_A](uploads/4eb9b10b70f722a5f6840422324cea51/US01_A.png)
![US01_B](uploads/289ec9115507fc5681178e120f71fa22/US01_B.png)

# Acceptance Test Case #2 - Restaurant checks reservations
<div class="ritz grid-container" dir="ltr">

<table class="waffle" cellspacing="0" cellpadding="0">

<thead>

<tr>

<th class="row-header freezebar-origin-ltr"></th>

<th id="0C0" style="width:158px;" class="column-headers-background">A</th>

<th id="0C1" style="width:195px;" class="column-headers-background">B</th>

<th id="0C2" style="width:176px;" class="column-headers-background">C</th>

<th id="0C3" style="width:265px;" class="column-headers-background">D</th>

<th id="0C4" style="width:335px;" class="column-headers-background">E</th>

<th id="0C5" style="width:252px;" class="column-headers-background">F</th>

<th id="0C6" style="width:196px;" class="column-headers-background">G</th>

<th id="0C7" style="width:143px;" class="column-headers-background">H</th>

<th id="0C8" style="width:220px;" class="column-headers-background">I</th>

</tr>

</thead>

<tbody>

<tr style="height: 20px">

<th id="0R0" style="height: 20px;" class="row-headers-background">

<div class="row-header-wrapper" style="line-height: 20px">1</div>

</th>

<td class="s0" dir="ltr">Test Scenario</td>

<td class="s1" dir="ltr">Test Case</td>

<td class="s2" dir="ltr">Pre Conditions</td>

<td class="s2" dir="ltr">Test Steps</td>

<td class="s2" dir="ltr">Test Data</td>

<td class="s2" dir="ltr">Expected Result</td>

<td class="s2" dir="ltr">Actual Results</td>

<td class="s2" dir="ltr">Pass/Fail</td>

<td class="s2" dir="ltr">Post Conditions</td>

</tr>

<tr style="height: 20px">

<th id="0R1" style="height: 20px;" class="row-headers-background">

<div class="row-header-wrapper" style="line-height: 20px">2</div>

</th>

<!-- SUBSTITUTE HERE -->

<td class="s3" dir="ltr" rowspan="5">#2 - Restaurant checks reservations</td>

<td class="s4" dir="ltr" rowspan="5">The owner of a restaurant checks the reservations for the next 5 days. That information is useful to make his business more profitable and reduce food waste</td>

<td class="s4" dir="ltr" rowspan="5">- Activated account - Logged in</td>

<td class="s4" dir="ltr" rowspan="5">1\. Navigate to the reservations tab</td>

<td class="s4" dir="ltr" rowspan="5">- number os scheduled meals for monday morning: 120 - number os scheduled meals for monday night: 90 (and do that also for the next 8 days) ... i can select one of the meals and check specifically the reviews for that one (having more information than just a score)</td>

<td class="s4" dir="ltr" rowspan="5">A table with the meals for the next 5 days, the number of people that intends to eat them, and how a specific meal is seen in the eyes of the customers</td>

<td class="s4" dir="ltr" rowspan="5">A table with the meals for the next 5 days ...</td>

<td class="s5" dir="ltr" rowspan="5">Pass</td>

<td class="s4" dir="ltr" rowspan="5"></td>


</tr>

<tr style="height: 20px">

<th id="0R2" style="height: 20px;" class="row-headers-background">

<div class="row-header-wrapper" style="line-height: 20px">3</div>

</th>

</tr>

<tr style="height: 20px">

<th id="0R3" style="height: 20px;" class="row-headers-background">

<div class="row-header-wrapper" style="line-height: 20px">4</div>

</th>

</tr>

<tr style="height: 20px">

<th id="0R4" style="height: 20px;" class="row-headers-background">

<div class="row-header-wrapper" style="line-height: 20px">5</div>

</th>

</tr>

<tr style="height: 97px">

<th id="0R5" style="height: 97px;" class="row-headers-background">

<div class="row-header-wrapper" style="line-height: 97px">6</div>

</th>

</tr>

</tbody>

</table>

</div>

# UI MOCKUP
![US02](uploads/8b643e0669e9c51938d35dbe9a9207cd/US02.png)

# Acceptance Test Case #3 - User metrics on the app

<div class="ritz grid-container" dir="ltr">

<table class="waffle" cellspacing="0" cellpadding="0">

<thead>

<tr>

<th class="row-header freezebar-origin-ltr"></th>

<th id="0C0" style="width:158px;" class="column-headers-background">A</th>

<th id="0C1" style="width:195px;" class="column-headers-background">B</th>

<th id="0C2" style="width:176px;" class="column-headers-background">C</th>

<th id="0C3" style="width:265px;" class="column-headers-background">D</th>

<th id="0C4" style="width:335px;" class="column-headers-background">E</th>

<th id="0C5" style="width:252px;" class="column-headers-background">F</th>

<th id="0C6" style="width:196px;" class="column-headers-background">G</th>

<th id="0C7" style="width:143px;" class="column-headers-background">H</th>

<th id="0C8" style="width:220px;" class="column-headers-background">I</th>

</tr>

</thead>

<tbody>

<tr style="height: 20px">

<th id="0R0" style="height: 20px;" class="row-headers-background">

<div class="row-header-wrapper" style="line-height: 20px">1</div>

</th>

<td class="s0" dir="ltr">Test Scenario</td>

<td class="s1" dir="ltr">Test Case</td>

<td class="s2" dir="ltr">Pre Conditions</td>

<td class="s2" dir="ltr">Test Steps</td>

<td class="s2" dir="ltr">Test Data</td>

<td class="s2" dir="ltr">Expected Result</td>

<td class="s2" dir="ltr">Actual Results</td>

<td class="s2" dir="ltr">Pass/Fail</td>

<td class="s2" dir="ltr">Post Conditions</td>

</tr>

<tr style="height: 20px">

<th id="0R1" style="height: 20px;" class="row-headers-background">

<div class="row-header-wrapper" style="line-height: 20px">2</div>

</th>

<!-- SUBSTITUTE HERE -->

<td class="s3" dir="ltr" rowspan="5">#3 - User Metrics on the app</td>

<td class="s4" dir="ltr" rowspan="5">The user can check is progress in the app. As the progress in the app increases, the benefits will also evolve. A user will evolve on the app depending on the comments he makes, the reservations, (...)</td>

<td class="s4" dir="ltr" rowspan="5">- Logged in</td>

<td class="s4" dir="ltr" rowspan="5">1\. Navigate to the tab wallet</td>

<td class="s4" dir="ltr" rowspan="5">The user has 200 points on a specific restaurant. He can click on the restaurant and check in what products he can spend those points. He can check how many points he earned on the last week/month and where.</td>

<td class="s4" dir="ltr" rowspan="5">A UI that represents all the data presented before</td>

<td class="s4" dir="ltr" rowspan="5">A wonderful UI that has all the information related to the actions a user can make with his points</td>

<td class="s5" dir="ltr" rowspan="5">Pass</td>

<td class="s4" dir="ltr" rowspan="5"></td>


<!-- END HERE -->
</tr>

<tr style="height: 20px">

<th id="0R2" style="height: 20px;" class="row-headers-background">

<div class="row-header-wrapper" style="line-height: 20px">3</div>

</th>

</tr>

<tr style="height: 20px">

<th id="0R3" style="height: 20px;" class="row-headers-background">

<div class="row-header-wrapper" style="line-height: 20px">4</div>

</th>

</tr>

<tr style="height: 20px">

<th id="0R4" style="height: 20px;" class="row-headers-background">

<div class="row-header-wrapper" style="line-height: 20px">5</div>

</th>

</tr>

<tr style="height: 97px">

<th id="0R5" style="height: 97px;" class="row-headers-background">

<div class="row-header-wrapper" style="line-height: 97px">6</div>

</th>

</tr>


</tbody>

</table>

</div>

# UI MOCKUP
![US03_A](uploads/7ea054f9245d613712b30c390c304cff/US03_A.png)
![US03_B](uploads/c3c9d6f04dbfce4a27061b02cb75aff4/US03_B.png)
![US03_C](uploads/0ba7a6ee9270626976c67b39e9d05ec9/US03_C.png)