
1) enable the basic authentication, directiohns on the readme
2) look at the code -- I think its pure java

 1) just like it is but with some minor improvements
 embed the viewer but not the search list into an app,  i.e. into HPTool and Admin -- in place of where it currenhtly views emails
 #2 is a streatch goal
so low prioority
 3) slight improvemnets to the GUI ---
A)  search on other fields besides reipiehnt,  allow wildcard or regex or substrihng match
 ( currently must be exact recipient match)
 B)  a pagenater  -- current GUI sucks if you have > 100 or so mail
C) -- may be best done outside the tool,  but -- the ability to strip off 1 layer of SMTP headers
if you notice they are all "To""    sw-xxxx@hpe.taylorportals.com
thats becuase i have them forwarded from SES --  Id like to strip off that layer
 but dont do anyting there yet just see if you can figure out what lib or code they use to read the SMTP
D)  See if we can directly inject mails instead of having to use SMTP to get them in -


* View Emails with headers
* use the forwarding capabilities

* in admin, look at the email template -> preview -< test by send ing , view message sent.
* cds dist_message_data -> store to S3.   
* Currently we dont' show bounces.
* hpe2, portal , should to see bounced email. then popup the Holdmail popup.


http://hpe2.nexstra.com:8181/
