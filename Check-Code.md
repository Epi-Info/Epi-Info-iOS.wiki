## Using Check Code in Epi Info for iOS

Epi Info for iOS now supports a subset of the Check Code available in Epi Info for Windows. Supported features include:
* IF-THEN-ELSE
* ASSIGN
* CLEAR
* ENABLE/DISABLE

For and example of using Check Code in the iOS app, follow the steps in [Part 1 of the Tutorial](https://github.com/Epi-Info/Epi-Info-iOS/wiki/Data-Collection) to load the Salmonellosis form onto your iOS device. (Salmonellosis is one of several sample projects that are packaged with Epi Info for Windows.)

Important: Be sure to right-click on the Survey_Final form when creating the template.

Salmonellosis contains the following Check Code:
`/*
 1. Choose a block from the upper right list to create a block for the action to occur.
 2. Select a command to add to the block from the lower right list.
 All Check Code commands must be within a block.
*/

Page [Page 1]
 Before
  //add code here
 IF Ill = (+) THEN
   ENABLE OnsetDate
   ENABLE DeathDate
   ENABLE DiagDate
   ENABLE LabReportDate
   ENABLE CHDDate
   ENABLE Status
   //ENABLE Investigated
   //ENABLE Interviewed
   ENABLE SymptomaticAtInterview
   ENABLE Outcome
   ENABLE AbdominalPain
   ENABLE Nausea
   ENABLE Diarrhea
   ENABLE Vomiting
   ENABLE Fever
   ENABLE Asymptomatic
   ENABLE OtherSymptom
   ENABLE OtherSymptomSpecify
  ELSE
   DISABLE OnsetDate
   DISABLE DeathDate
   DISABLE DiagDate
   DISABLE LabReportDate
   DISABLE CHDDate
   DISABLE Status
   //DISABLE Investigated
   //DISABLE Interviewed
   DISABLE SymptomaticAtInterview
   DISABLE Outcome
   DISABLE AbdominalPain
   DISABLE Nausea
   DISABLE Diarrhea
   DISABLE Vomiting
   DISABLE Fever
   DISABLE Asymptomatic
   DISABLE OtherSymptom
   DISABLE OtherSymptomSpecify
 End-If
 IF OtherSymptom = (-) THEN
  HIDE OtherSymptomSpecify
 END-IF 
 End-Before
End-Page

Field OtherSymptom
 Click
  IF OtherSymptom = (-) THEN
   HIDE OtherSymptomSpecify
   CLEAR OtherSymptomSpecify
  ELSE
   UNHIDE OtherSymptomSpecify
  END-IF
 End-Click
End-Field

Page [Page 3]
 Before
  IF AttendPicnic = (-) THEN
   DISABLE AteAtNoon
   DISABLE AteAt2
   DISABLE AttendeeType
   DISABLE Group_PicnicFoodsEaten
  ELSE
   ENABLE AteAtNoon
   ENABLE AteAt2
   ENABLE AttendeeType
   ENABLE Group_PicnicFoodsEaten
  END-IF
 End-Before
End-Page

Field AttendPicnic
 After
  IF AttendPicnic = (-) THEN
   DISABLE AteAtNoon 
   DISABLE AteAt2
   DISABLE AttendeeType
   DISABLE Group_PicnicFoodsEaten
   CLEAR AteAtNoon
   CLEAR AteAt2
   CLEAR AttendeeType
   CLEAR Group_PicnicFoodsEaten
  ELSE
   ENABLE AteAtNoon
   ENABLE AteAt2
   ENABLE AttendeeType
   ENABLE Group_PicnicFoodsEaten 
  END-IF
 End-After
End-Field

Field Ill
 After
  //add code here
  IF Ill = (+) THEN
   ENABLE OnsetDate
   ENABLE DeathDate
   ENABLE DiagDate
   ENABLE LabReportDate
   ENABLE CHDDate
   ENABLE Status
   //ENABLE Investigated
   //ENABLE Interviewed
   ENABLE SymptomaticAtInterview
   ENABLE Outcome
   ENABLE AbdominalPain
   ENABLE Nausea
   ENABLE Diarrhea
   ENABLE Vomiting
   ENABLE Fever
   ENABLE Asymptomatic
   ENABLE OtherSymptom
   ENABLE OtherSymptomSpecify
  ELSE
   DISABLE OnsetDate
   CLEAR OnsetDate
   DISABLE DeathDate
   CLEAR DeathDate
   DISABLE DiagDate
   CLEAR DiagDate
   DISABLE LabReportDate
   CLEAR LabReportDate
   DISABLE CHDDate
   CLEAR CHDDate
   DISABLE Status
   CLEAR Status
   //DISABLE Investigated
   //CLEAR Investigated
   //DISABLE Interviewed
   //CLEAR Interviewed
   DISABLE SymptomaticAtInterview
   CLEAR SymptomaticAtInterview
   DISABLE Outcome
   CLEAR Outcome
   DISABLE AbdominalPain
   CLEAR AbdominalPain
   DISABLE Nausea
   CLEAR Nausea
   DISABLE Diarrhea
   CLEAR Diarrhea
   DISABLE Vomiting
   CLEAR Vomiting
   DISABLE Fever
   CLEAR Fever
   DISABLE Asymptomatic
   CLEAR Asymptomatic
   DISABLE OtherSymptom
   CLEAR OtherSymptom
   DISABLE OtherSymptomSpecify
   CLEAR OtherSymptomSpecify   
  END-IF
 End-After
End-Field

Field DOB
 After
  ASSIGN Age = YEARS(DOB, 5/5/2012)
  IF Age <18 AND ParentName = (.) THEN
   DIALOG "You are less than 18 years old but no parent name has been provided.  Please verify the information." TITLETEXT="Alert"
   HIGHLIGHT ParentName
   GOTO ParentName
  END-IF

 End-After
End-Field

Field Outcome
 After
  IF Outcome = "Died" AND DeathDate = (.) THEN
   DIALOG "Warning: Death was specified as the outcome for this case, but no date of death was provided." TITLETEXT="Warning"
  ELSE
  IF Outcome <>"Died" AND DeathDate <> (.) THEN
   DIALOG "Warning: You specified a Date of Death but case outcome is not Died.  Please verify." TITLETEXT="Warning"
  END-IF
  END-IF
 End-After
End-Field

Page [Page 2]
 Before
  //add code here
  IF HandledRawMeat = (+) THEN
   ENABLE Group_RawMeats
  ELSE
   DISABLE Group_RawMeats
   CLEAR Group_RawMeats
  END-IF
 End-Before
End-Page


Field AteAt2
 After
  IF AteAt2 = (-) AND AteAtNoon = (-) THEN
   DISABLE Group_PicnicFoodsEaten
   CLEAR Group_PicnicFoodsEaten
  ELSE
   ENABLE Group_PicnicFoodsEaten
  END-IF
 End-After
End-Field

Field HandledRawMeat
 After
  //add code here
  IF HandledRawMeat = (+) THEN
   ENABLE Group_RawMeats
  ELSE
   DISABLE Group_RawMeats
   CLEAR Group_RawMeats
  END-IF
 End-After
End-Field


Field FirstName
 After
  //add code here
//  AUTOSEARCH FirstName LastName DISPLAYLIST FirstName LastName Age DOB 
 End-After
End-Field


Field Asymptomatic
 Click 
  IF Asymptomatic = (+) THEN
   ASSIGN AbdominalPain = (-)
   ASSIGN Diarrhea= (-)
   ASSIGN Fever = (-)
   ASSIGN Nausea = (-)
   ASSIGN Vomiting = (-)
   ASSIGN OtherSymptom = (-)
   ASSIGN OtherSymptomSpecify=(.)
  END-IF
 End-Click
End-Field
Field AbdominalPain
 Click
  IF AbdominalPain = (+) THEN
   ASSIGN Asymptomatic = (-)
  END-IF  
 End-Click
End-Field
Field Diarrhea
 Click
  IF Diarrhea = (+) THEN
   ASSIGN Asymptomatic = (-)
  END-IF  
 End-Click
End-Field
Field Fever 
 Click
  IF Fever = (+) THEN
   ASSIGN Asymptomatic = (-)
  END-IF  
 End-Click
End-Field
Field Nausea 
 Click
  IF Nausea = (+) THEN
   ASSIGN Asymptomatic = (-)
  END-IF  
 End-Click
End-Field
Field Vomiting 
 Click
  IF Vomiting = (+) THEN
   ASSIGN Asymptomatic = (-)
  END-IF  
 End-Click
End-Field


Field ParentName
 After
  //add code here
  UNHIGHLIGHT ParentName
 End-After
End-Field`

[Home](https://github.com/Epi-Info/Epi-Info-iOS/wiki/)<br>