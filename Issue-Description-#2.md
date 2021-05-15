**WORK IN PROGRESS**

Done for the Masters Degree in Software Engineering, at Faculdade da Engenharia da Universidade do Porto. Software Evolution and Program Comprehension Course.

# **Export Lyrics as PDF**

The issue ( which can be found at [https://github.com/nukeop/nuclear/issues/744](https://github.com/nukeop/nuclear/issues/744) ) Export Lyrics as PDF, is meant to provide a way in which a user can Export the Lyrics of the song being Played to PDF

Normal View of Nuclear Music App showing the Lyrics of a Song but without the Export Lyrics Feature

![](https://user-images.githubusercontent.com/80167168/118298957-10a33880-b4d8-11eb-8ce3-31625f56e2ab.png)

# **Requirements**

The Issue at hand is to make the User to be able to Export the Lyrics of a song to PDF, Users may want to be able to download and have a copy of the Lyrics to a song for reference purposes or other Reasons


The requirement listing is:

Export Lyrics as PDF

# **Design Of The Fix**

To design the fix, it was necessary to understand how the previous flow of the Lyrics Feature Works. Given that it was only possible to View the Lyrics and the Export Lyrics Feature was not included.
![](https://user-images.githubusercontent.com/80167168/118294607-cbc8d300-b4d2-11eb-8ef4-602330caa550.png)

	
A Major requirement to fix this issue is jsPDF a Third-Party Library, JSPDF is a HTML5 client-side solution for generating PDFs. This is perfect for event tickets, reports, and certificates.

More details on the Library can be found here https://rawgit.com/MrRio/jsPDF/master/docs/index.html

To Implement this fix we installed jsPDF to the application using node npm as shown below
![](https://user-images.githubusercontent.com/80167168/118294697-e602b100-b4d2-11eb-8ee7-926ce2cec39b.png)


Also here is a Usage Screenshot of jsPDF on how to implement it

![](https://user-images.githubusercontent.com/80167168/118294703-e69b4780-b4d2-11eb-94a9-7a2c64040bb7.png)

Nuclear App is divided in to several packages and files namely, actions, components, constants, selectors, store and so on. 
It was concluded that the Fix will be done on the LyricsView component and that the button till be added at the end of the Lyrics.
We added the Export Lyrics button to the bottom of the page after the Lyrics as shown here

During the course of trying the implement the code using jsPDF, We discovered that jsPDF is mainly used for web pages built with HTML, Javascript and not so many documentations are available as reference for Typescript Applications usage

The suggested fix, observable in the figure below, Will have an Export Lyrics Button at the End of the Lyrics. So that When Users Want to Export the Lyrics, They can click on the Export Lyrics button which will Pop up a Save Document Dialog
To add this feature we decided to add an Export Lyrics Button that when clicked on will call the createPDF Function using the jsPDF Library and After 40 lines of Lyrics will continue to the next Page
![](https://user-images.githubusercontent.com/80167168/118298973-1567ec80-b4d8-11eb-9131-f17a09bb5f8e.png)

We had the issue of Lyrics only filling up One Page and Also the issue of Lyrics not showing properly, This was fixed by increasing the number of Lines passed so that after the current page is filled, It adds a new page and continues the lyrics on it.
The issue of the Exported PDF file adding an extra empty page also came up and we fixed by Deleting the empty page if Lyrics is empty.

We also Added a Feature to Auto-generate the Artist name and Track name to save the PDF with When the Save Dialogs Pops Up 





# **Source Files Modified**

* nuclear\packages\app\app\components\LyricsView\index.tsx - jsPDF was imported and a createPDF function was created to handle the Fix

* nuclear\packages\app\app\LyricsView\styles.scss  - The scss file, where we styled the Export Lyrics Button we added

* nuclear\packages\app\app\package.json - The JSON that where we added the jsPDF Dependencies to allow the Library to function

# **Source of the Fix**

Since the project uses Electron, the components are developed using the React language. For the LyricsView/index.tsx file (Parent Component) only one change is performed

jsPDF can be imported just like any other 3rd party library, It is imported to our code as shown here

```javascript
import { jsPDF} from 'jspdf';
```
Then we created a typescript function {createPDF}, This function will be invoked after clicking the Export Lyrics button. We decided that an exported lyrics should have an Heading so we set the Font Size for the text to 25 and also set the font to be bold.
It appends the Name of the Artist and Track Name and Prints it as the header

```typescript
function createPDF () {
    let pdf = new jsPDF();

    let margins =  {
      top: 9,
      left: 10
    };
    
    // Print Headers
    let name = track.name
    let artist = track.artist
    pdf.setFontSize(25);
    pdf.setFont('times', 'bold')
  
    pdf.text(name + " - " + artist, margins.left, margins.top);
    
    // To Export the Lyrics
    let lyrics = lyricsStr;
    let lyricsOfThePage = "";
	  let nbrLineBreak = 0;
    pdf.setFont("Calibri", "Bold");
    pdf.setFontSize(16);

```
To solve the issues we faced Like:
The function only generating a page with incomplete Lyrics
The function generating an extra page with empty content and other page and margin errors we fixed it by adding the following code

```typescript

// To Export the Lyrics
    let lyrics = lyricsStr;
    let lyricsOfThePage = "";
	  let nbrLineBreak = 0;
    pdf.setFont("Calibri", "Bold");
    pdf.setFontSize(16);
	  
	  for(let i = 0; i < lyrics.length; i++){
		  lyricsOfThePage += lyrics[i];
		  
		  //At the end of each line, increase the number of line passed
		  if(lyrics[i] == '\n'){
			  nbrLineBreak++;
		  }
		  
		  //When 40 lines are passed
		  //Add the lyrics en the current page, add a new page and continue the lyrics on it
		  //Resets to default values of nbrLineBreak and lyricsOfThePage
		  if(nbrLineBreak == 40){
			  pdf.text(lyricsOfThePage, margins.left, margins.top+10);
			  pdf.addPage();
			  nbrLineBreak = 0;
			  lyricsOfThePage = "";
		  }
	  }
    //If after the loop, lyricsOfThePage is empty, delete the last page added which is empty
	  //Else add the last part of the lyrics
	  if(lyricsOfThePage == ""){
		  pdf.deletePage(pdf.internal.getNumberOfPages());
	  }
	  else{
		  pdf.text(lyricsOfThePage, margins.left, margins.top+10);
	  }

    return  pdf.save(name + "_" + artist +"_Lyrics.pdf");
  
  }
};
export default LyricsView;

```

The code above ensures that:
At the end of each line, the number of line passed is increased
When 40 lines of lyrics is passed, It adds a New Page and continues the lyrics on that new Page


CODES HERE
The styling code for the Export Button is presented (file LyricsView\styles.scss) just so it is better understood how the fix was approached graphically:

```css
.export_button {
    display: flex;
  justify-content: center;
  align-items: center;
    color: white;
    background: transparent;
    padding: 0.375rem 2.5rem;
    border-radius: 1.5rem;
    display: inline-block;
    margin-left: 10rem;
    box-shadow: 0px 5px 5px 0px rgba(0, 0, 0, 0.18),
    0px 5px 20px 0px rgba(0, 0, 0, 0.09);

    &:hover {
      
      background: plum;
    }
  }
```


# **Result Image**

Image Showing the Export Lyrics Button we added:
![](https://user-images.githubusercontent.com/80167168/118298976-16991980-b4d8-11eb-9219-06f3e9cb8be0.png)

Image Showing Save File Dialog that Pops Up when User Clicks on the Export Lyrics Button
![](https://user-images.githubusercontent.com/80167168/118298978-1731b000-b4d8-11eb-8dd2-9a775d179eeb.png)

This Image shows the resulting output PDF file of the lyrics we exported 

![](https://user-images.githubusercontent.com/80167168/118344032-11fa5280-b524-11eb-833f-2cbda69cc237.png)

A Copy of the complete PDF file can be found here: https://github.com/jtmobs/git_practice/files/6481714/Love.On.The.Brain_Rihanna_Lyrics.pdf

# **Submit the Fix**

**The pull request is found at [https://github.com/nukeop/nuclear/pull/943](https://github.com/nukeop/nuclear/pull/943)**


