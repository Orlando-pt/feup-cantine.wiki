# Acceptance Test Case #12 - User intends to eat with a group of colleagues at a certain restaurant (DEPRECATED)

## UI Mockup [#12](https://gitlab.com/feup-tbs/gitlabquestforsofteng/les2122_team_b/feup-cantine/-/wikis/UI-Mockup-%2312)

<div>

<table>
<tr>
<th>

</th>
<th>A</th>
<th>B</th>
<th>C</th>
<th>D</th>
<th>E</th>
<th>F</th>
<th>G</th>
<th>H</th>
<th>I</th>
</tr>
<tr>
<th>

<div>1</div></th>
<td>Test Scenario</td>
<td>Test Case</td>
<td>Pre Conditions</td>
<td>Test Steps</td>
<td>Test Data</td>
<td>Expected Result</td>
<td>Actual Results</td>
<td>Pass/Fail</td>
<td>Post Conditions</td>
</tr>
<tr>
<th>

<div>2</div></th>
<td rowspan="5">

#12 - User intends to eat with a group of colleagues at a certain restaurant
</td>
<td rowspan="5">A single user can intend to eat with a group of colleagues. The application should provide a easy way to do that.</td>
<td rowspan="5">

* Logged in
</td>
<td rowspan="5">

1. Navigate to 'Restaurants' or 'Favorites' 
2. Select the desired restaurant 
3. Select a day and launch or dinner
4. Select option "Eat with Group" 
5. Specify how many colleagues he/she will eat with in the field "How many colleagues?" 
6. Click "Save intent"
</td>
<td rowspan="5">

Eat with a group: false/true If true, the field "How many colleagues" is shown. How many colleagues: 3 (<span dir="">Optional</span> user can specify which friends are eating with him) button "Save Intent"
</td>
<td rowspan="5">A pop-up shows up confirming that the intent was given with success</td>
<td rowspan="5">Intent saved</td>
<td rowspan="5">Pass</td>
<td rowspan="5">Intent saved for that user on that restaurant on DB. If the user provides the names of the colleagues, they will also be stored on DB. Otherwise, only the number of intents will be increased.</td>
</tr>
<tr>
<th>

<div>3</div></th>
</tr>
<tr>
<th>

<div>4</div></th>
</tr>
<tr>
<th>

<div>5</div></th>
</tr>
<tr>
<th>

<div>6</div></th>
</tr>
</table>

</div>