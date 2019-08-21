### Adding Check Code to Forms in Form Designer

The Epi Info iOS app allows the user to add some Check Code functions to forms created in the app.

To demonstrate this feature, I have created a short form that, without Check Code, would allow nonsensical data entry errors. I will use the app to add Checkcode that will prevent users from making these errors.

The four errors I want to use Check Code to prevent are:
1) Having a value for Onset Date when a subject is not sick.
2) Having a value for Pregnant when a subject is not Female.
3) Having a value for Age that does not align with Date of Birth.
4) Having more than one of the mutually exclusive Thing 1, Thing 2, and Thing 3 selected at the same time.

I will begin by adding Page Check Code to DISABLE Onset Date unless Sick equals "Yes"; DISABLE Pregnant unless Sex equals "Female"; and DISABLE Age unconditionally. Then I will add Control Check Code to compute and populate Age; clear any checks in the mutually exclusive Things when another Thing is selected; and conditionally ENABLE, DISABLE, and CLEAR Onset Date and Pregnant.

To add Page Check Code, scroll down and touch a blank space on the form.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode00.PNG)<br>

Scroll the menu and select Check Code.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode01.PNG)<br>

Check Code can execute at page load (Before) or when the user leaves the page (After). For now, the iOS app writes Check Code to execute Before data is entered on a page. Touch "Before".

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode02.PNG)<br>

Touch "IF-THEN-ELSE Statement".

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode03.PNG)<br>

Now I supply an IF Condition, a Then Action, and optionally an Else Action. I will build these one at a time. First touch the text area under "IF Condition".

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode04.PNG)<br>

This screen contains a text area to build and display the IF Condition. I can type in this area. And I can also use the drop-down list and buttons as shortcuts to typing.

This IF-THEN-ELSE block will ENABLE Onset Date if Sick is "Yes" and DISABLE Onset Date otherwise. So the IF Condition is Sick being equal to "Yes". Yes/No fields have stored values of 1 and 2. So the condition I want to build is Sick = 1.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode05.PNG)<br>

I start by selecting the variable name from the list.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode06.PNG)<br>

Then I use the Equals (=) button to add the Equals sign. And then I use the native keyboard to type the 1.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode06a.PNG)<br>

Now that I have built the IF Condition, I am ready to add the THEN Action. After touching Save on the IF Condition screen, and then touching the text area under "THEN", I see the screen for building the THEN Action. It is similar to the IF Condition screen. I can type in the text area, and I can use the drop-down and buttons for shortcuts.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode06b.PNG)<br>

I use the "ENABLE" button and the drop-down to make "ENABLE OnsetDate" the THEN Action.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode06c.PNG)<br>

After touching Save on the THEN Action screen and then touching the text area under "ELSE", I see the screen for building the ELSE Action.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode06d.PNG)<br>

I want to disable the Onset Date field if Sick is either missing or "No". So here I use the DISABLE button and the drop-down to make "DISABLE OnsetDate" the ELSE Action.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode07.PNG)<br>

The IF Condition, THEN Action, and ELSE Action are all set and will be stored when I touch "Save".

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode08a.PNG)<br>

I repeat this process for Sex and Pregnant.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode09.PNG)<br>
![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode10.PNG)<br>
![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode11.PNG)<br>

When I repeat the process again to DISABLE Age, I want Age to always be disabled. So I enter an IF Condition that is always true, like 0 = 0.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode12.PNG)<br>

And I make "DISABLE" Age both the THEN Action and the ELSE Action.

Touch Save to close the IF-THEN-ELSE builder.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode13.PNG)<br>

Touch Close to close the Before Check Code screen.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode14.PNG)<br>

Touch Close to exit the Check Code Builder.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode15.PNG)<br>

I can view the Template and Check Code from the Form Designer. Touch the blank space.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode16.PNG)<br>

Scroll to the bottom of the menu and touch "Show Form Template".

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode17.PNG)<br>

This displays the XML Template file.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode18.PNG)<br>

It can be zoomed by pinching.

Touch "Check Code View" to see the Check Code in a more readable format.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode19.PNG)<br>
![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode20a.PNG)<br>

The Check Code viewer can also be zoomed.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode21a.PNG)<br>

Next I will ENABLE, DISABLE, and CLEAR Onset Date when the value of Sick changes. In Form Designer, touch the Sick control to open its setup screen. Then touch "Field Check Code".

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode22.PNG)<br>

Field Check Code can execute before the value is set, or after. For now, only After is available in this app. Touch "After".

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode23.PNG)<br>

Touch "IF-THEN-ELSE Statement".

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode24.PNG)<br>

The IF-THEN-ELSE block is built the same here as it was in Page Check Code. But this time, I add a second command to the ELSE Action: If Sick is not "Yes", then I want to DISABLE *and* CLEAR OnsetDate. I can use the <return> button to move the cursor to the next line before using the CLEAR button and the drop-down to write the CLEAR statement.

Then touch "Save".

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode25.PNG)<br>

Touch "Save" again.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode26.PNG)<br>

Touch "Close".

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode27.PNG)<br>

Touch "Close" again.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode28.PNG)<br>

And finally, touch "Save" on the Yes/No control setup screen to store the Check Code.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode29.PNG)<br>

Follow similar steps for the Sex Legal Values control to ENABLE, DISABLE, and CLEAR the Pregnant Checkbox.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode30.PNG)<br>
![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode31.PNG)<br>
![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode32.PNG)<br>
![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode33.PNG)<br>
![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode34.PNG)<br>
![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode35.PNG)<br>
![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode36.PNG)<br>

Touch the Date of Birth control on the Form Designer screen to open its setup screen.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode37.PNG)<br>

Touch "After".

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode38.PNG)<br>

The Check Code builder is a little different for the Date control. It allows the use of date math functions to assign values outside of IF-THEN-ELSE blocks. But I am more restrictive in this example and am creating conditions for computing age. Before executing the YEARS function, I will require both Date of Birth and Onset Date to be non-missing, otherwise I will CLEAR the value of Age.

So touch "IF-THEN-ELSE Statement".

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode39.PNG)<br>

On the IF Condition screen, I use the drop-down, the less than and greater than buttons, and the Missing button to represent the "DOB is not missing" condition in proper Check Code syntax.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode40.PNG)<br>

Because DOB *and* OnsetDate are needed to compute Age, I need a second part of this IF Condition. So I use the AND button along with the drop-down and the less than, greater than, and Missing buttons to finish the condition.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode41.PNG)<br>

If these conditions are met, the THEN Action is to ASSIGN the Age control the YEARS difference between the two date fields.

I can use a combination of the drop-down, buttons, and typing to make this statement.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode42.PNG)<br>
![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode43.PNG)<br>

And the ELSE Action is to clear the value of Age at Onset.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode44.PNG)<br>

Save and Close everything, and then repeat these steps for the Age at Onset field.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode45.PNG)<br>
![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode46.PNG)<br>
![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode47.PNG)<br>
![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode48.PNG)<br>
![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode49.PNG)<br>
![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode50.PNG)<br>
![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode51.PNG)<br>

Now I will create the Check Code to prevent multiple selections of the Thing Checkboxes.

Touch the Thing 1 Control.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode52.PNG)<br>

Touch "Field Check Code".

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode53.PNG)<br>

Touch "After". (After one box is checked, the others will clear.)

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode54.PNG)<br>

Touch "IF-THEN-ELSE Statement.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode55.PNG)<br>

On the IF Condition screen, I use the drop-down and buttons to write:

Thing1 = Yes/True

"Yes/True" is represented by "(+)" in Check Code language.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode56.PNG)<br>

The THEN Action when Thing1 is checked (=) is to clear the other two checkboxes.

I use the CLEAR button and the drop-down to write this.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode57.PNG)<br>

The IF Condition and THEN Action for Thing 1. There is no ELSE Action necessary for this condition so that field is simply let blank.
 
![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode58.PNG)<br>

Close and Save all screens back to the Form Designer and repeat this process for Thing2 and Thing3.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode59.PNG)<br>
![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode60.PNG)<br>
![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode61.PNG)<br>

Here is a view of the Form Template. The CheckCode attribute contains a long and difficult-to-read string of text now.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode62.PNG)<br>

The next three screen shots show the Check Code view with Page and Control Check Code.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode63a.PNG)<br>
![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode64.PNG)<br>
![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode65.PNG)<br>

I open the form for data entry and see that it all works as desired.

Selecting Yes for Sick enables the Onset Date field, and entering two dates computes and displays Age at Onset, while leaving that field disabled.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode66.PNG)<br>

Clearing Onset Date clears Age at Onset.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode67.PNG)<br>

Selecting "Female" enables the Pregnant checkbox.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode68.PNG)<br>

Selecting "Male" disables and clears the Pregnant checkbox.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode69.PNG)<br>

Selecting any "Thing" checkbox clears the other two.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode70.PNG)<br>

Here is a flaw in the Check Code I have written so far.

I can select Yes for Sick, enabling Onset Date. Then I can select an Onset Date, computing and displaying Age at Onset. Then, If I change Sick to No, Onset Date is cleared and disabled, but the value for Age at Onset remains. This could lead to not-sick subjects having ages at onset, which would be bad data.

So I need to go back and edit the Check Code for Sick to make non-Yes values CLEAR Age at Onset, as well as DISABLing and CLEARing Onset Date.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode71.PNG)<br>

To do this, I tap the button to "Manage" this form. Then I touch "Edit Sample From".

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode72.PNG)<br>

I touch the Sick control on the Form Designer and navigate back to the IF Builder screen.

Because I already have an IF-THEN-ELSE block saved, I have the option to Edit. Touch Edit.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode73.PNG)<br>

I see and touch the beginning of the IF-THEN-ELSE statement that I wrote earlier.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode74.PNG)<br>

This displays what I wrote earlier. I need to add "CLEAR AgeatOnset" to the ELSE Action.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode75.PNG)<br>

I touch the ELSE Action field to enter the ELSE Action builder. I touch the text area and notice that the cursor is on the line below the "CLEAR OnsetDate" line. I can clear multiple fields with a single CLEAR statement. So I use backspace to move the cursor to the end of the previous line.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode76.PNG)<br>
![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode77.PNG)<br>

Then I can just use the drop-down to add AgeatOnset to the CLEAR statement.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode78.PNG)<br>
![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode79.PNG)<br>
![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode80a.PNG)<br>

Now I can open the form for data entry and see that this new Check Code edit causes Age at Onset to clear when a non-Yes value of Sick is selected.

![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode81.PNG)<br>
![Check Code](https://github.com/zfj4/Epi-Info-iOS/blob/master/CheckCode82.PNG)<br>
<br>
[Home](https://github.com/Epi-Info/Epi-Info-iOS/wiki/)<br>