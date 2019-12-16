Welcome to the amman-301d2 wiki!
  SMACSS and Responsive Web Design:
Whats Float?
float its related to position , and its have four property : ( left , right , inherit ,None ) also you can clear float .
In Your CSS sheet you can devided your CSS Code to make it easy and simple to read by creat and devided it to these sections : 
Modules: are the reusable, modular parts of our design like navbar, sidebar and some elements that are repeated in the site.
Theme: Theme rules are similar to state rules in that they describe how modules or layouts might look. It is more applicable for larger sites with shared elements that look different throughout.
State: are ways to describe how our modules or layouts will look when they are into a particular state (e.g. active, inactive, expanded, hidden). These are prefixed with is-, e.g. is-active, is-inactive, is-expanded, is-hidden.
Layout: divides a page into sections with elements like header, footer, main page, etc. Layouts hold one or more modules together. Often developers show layout elements by prefixing the class with l-, e.g. l-header, l-footer.
Base: are the defaults values. They are like the padding, margin, border, font and other properties, this values are used on the entire web site and all elements. 
________________________________________________________________________________________________________________
JQuery
What is JQuery?
it's a simple way to access java script library , so you can write your code in easy way with a few lines of code .
 
We should to know how to (SELECT ELEMENTS, PERFORM TASKS and HANDLE EVENTS ).
- Select Element :
we can select element by class name , for example : 
$('p.hello').addClassName('welcome'); >>>>> Note : the ($) just for to use jquery method .

Why we use Jquery?
Jquery make the code written by javaScript more simple.

-Finding Element: 
you can find your element in different ways , you can find it by id name , or by direct element name .

- Get and Set Data:
we try to use html() to get the information from element : 
var pEl = $('p').html();   and you can set any content by doing 
$('p').html('value');

You can use ready() method just to check if your page ready for your code to work with .
Example:
$(document).ready(myFunction(){
//
}); 
or just like this : 
$(myFunction(){
});
What's the different between html() and text()?
.
html() : give to you the element with html content and receive only HTML inside first element .
.text() : used to get text content from jquery selector .
These Methods for updating elements:
.html () , .text(),  .replaceWith() , .remove()
These Methods for inserting elements:
.before() , .append() , .after() , .prepend()

EVENT METHOD : 
we can use .on() method to handel all event.

 Pair Programming : 
Thats mean share the work in 2 people , and there's many useful for that , work in pair allows you to sharing idea with other, to respect others and to accept others. 
_______________________________________________________________________________________________________________________

 Handlebars: its  templating engine which is popular and clear , and its based on Mustache template language.
-How to add it to our project :
there's two link depend on it if from CDN or from file.
-Who to write  Templates:
by using <script> tag .
-about Expression : 
any expression you write it its shown as HTML tag.
you should not that : Handlebars doesn't allow you to write JavaScript directly within templates.
-Helper : 
you can access it by using it an expression {{helperName}};
- Block helpers:
you can  create a block helper by using another time 
  
