# cURL approaches

# page request
```
curl -L -c cookie.txt 'https://arowsr.afrc.af.mil/arows-r/member.do' -H 'Accept-Encoding: gzip, deflate, br' -H 'Accept-Language: en-US,en;q=0.9' -H 'Upgrade-Insecure-Requests: 1' -H 'User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_13_3) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/63.0.3239.132 Safari/537.36' -H 'Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,image/apng,*/*;q=0.8' -H 'Referer: https://arowsr.afrc.af.mil/arows-r/login.do' -H 'Connection: keep-alive' -H 'Cache-Control: max-age=0' --compressed --insecure
```
# now login
```
curl -L -b cookie.txt 'https://arowsr.afrc.af.mil/arows-r/login.do' -H 'Origin: https://arowsr.afrc.af.mil' -H 'Accept-Encoding: gzip, deflate, br' -H 'Accept-Language: en-US,en;q=0.9' -H 'Upgrade-Insecure-Requests: 1' -H 'User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_13_3) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/63.0.3239.132 Safari/537.36' -H 'Content-Type: application/x-www-form-urlencoded' -H 'Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,image/apng,*/*;q=0.8' -H 'Cache-Control: max-age=0' -H 'Referer: https://arowsr.afrc.af.mil/arows-r/dod_consent.do?actionButton=OK' -H 'Connection: keep-alive' --data 'username=ssn&password=my_real_password&action=Login' --compressed --insecure
```
# go to member page
```
curl -L -b cookie.txt 'https://arowsr.afrc.af.mil/arows-r/member.do' -H 'Accept-Encoding: gzip, deflate, br' -H 'Accept-Language: en-US,en;q=0.9' -H 'Upgrade-Insecure-Requests: 1' -H 'User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_13_3) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/63.0.3239.132 Safari/537.36' -H 'Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,image/apng,*/*;q=0.8' -H 'Referer: https://arowsr.afrc.af.mil/arows-r/login.do' -H 'Connection: keep-alive' -H 'Cache-Control: max-age=0' --compressed --insecure
```
# getting onto utaps . . . 
```
curl 'https://arowsr.afrc.af.mil/arows-r/utaps_login_confirmation.do' -H 'Accept-Encoding: gzip, deflate, br' -H 'Accept-Language: en-US,en;q=0.9' -H 'Upgrade-Insecure-Requests: 1' -H 'User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_13_3) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/63.0.3239.132 Safari/537.36' -H 'Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,image/apng,*/*;q=0.8' -H 'Referer: https://arowsr.afrc.af.mil/arows-r/utaps.do' -H 'Cookie: afrcookie=serverP5; BIGipServerAROWS_PROD=!fjV8yJJ2yuZYH9FItD9jmmyiP48/h+YVt82bKhc4jL6tJoAQGN0BRfFqNKhLkylY5Obc3vbi+L7AiJk=; JSESSIONID=zQddCTCNWoE929pgFaVT0tcFblr-dnHvZzJpOuVobz0JIj2FE-xh!2056207820' -H 'Connection: keep-alive' --compressed --insecure
```
# utaps redirect
```
curl 'https://arowsr.afrc.af.mil/arows-r/utaps_redirect.do' -X POST -H 'Cookie: afrcookie=serverP5; BIGipServerAROWS_PROD=!fjV8yJJ2yuZYH9FItD9jmmyiP48/h+YVt82bKhc4jL6tJoAQGN0BRfFqNKhLkylY5Obc3vbi+L7AiJk=; JSESSIONID=zQddCTCNWoE929pgFaVT0tcFblr-dnHvZzJpOuVobz0JIj2FE-xh!2056207820' -H 'Origin: https://arowsr.afrc.af.mil' -H 'Accept-Encoding: gzip, deflate, br' -H 'Accept-Language: en-US,en;q=0.9' -H 'Upgrade-Insecure-Requests: 1' -H 'User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_13_3) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/63.0.3239.132 Safari/537.36' -H 'Content-Type: application/x-www-form-urlencoded' -H 'Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,image/apng,*/*;q=0.8' -H 'Cache-Control: max-age=0' -H 'Referer: https://arowsr.afrc.af.mil/arows-r/utaps_login_confirmation.do' -H 'Connection: keep-alive' -H 'Content-Length: 0' --compressed --insecure
```
# to utaps
```
curl 'https://arowsr.afrc.af.mil/arows-r/utaps_login_confirmation.do' -H 'Accept-Encoding: gzip, deflate, br' -H 'Accept-Language: en-US,en;q=0.9' -H 'Upgrade-Insecure-Requests: 1' -H 'User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_13_3) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/63.0.3239.132 Safari/537.36' -H 'Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,image/apng,*/*;q=0.8' -H 'Referer: https://arowsr.afrc.af.mil/arows-r/utaps.do' -H 'Cookie: afrcookie=serverP5; BIGipServerAROWS_PROD=!fjV8yJJ2yuZYH9FItD9jmmyiP48/h+YVt82bKhc4jL6tJoAQGN0BRfFqNKhLkylY5Obc3vbi+L7AiJk=; JSESSIONID=zQddCTCNWoE929pgFaVT0tcFblr-dnHvZzJpOuVobz0JIj2FE-xh!2056207820' -H 'Connection: keep-alive' --compressed --insecure
```
# utaps main page
```
curl 'https://utapsima.afrc.af.mil/utaps-ima/home.aspx' -H 'Accept-Encoding: gzip, deflate, br' -H 'Accept-Language: en-US,en;q=0.9' -H 'Upgrade-Insecure-Requests: 1' -H 'User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_13_3) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/63.0.3239.132 Safari/537.36' -H 'Accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,image/apng,*/*;q=0.8' -H 'Cache-Control: max-age=0' -H 'Cookie: ASP.NET_SessionId=xsn2iydxhwob11qzy3s5utuf' -H 'Connection: keep-alive' --compressed --insecure
```
# Webdata
```
__EVENTTARGET=ctl00$MainContent$ctl11$Calendar1

__EVENTARGUMENT=6607

__VIEWSTATE=really long random string...IlputY=

Ultrawebmenu1_clientState=[[[[null,null,null,null,null]],[[[[[null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null]],[],[]],[{},[]],null]],null],[{},[{},{}]],null]&ctl00

MainContent$hidCalendarMode=View&ctl00

MainContent$hidBuildIDT=true&ctl00$MainContent$hidRoleId=18

ctl00$_IG_CSS_LINKS_=styles.css|~/styles/dhtmlwindow.css|~/styles/modal.css|~/Styles/ig_WebTab.css|Styles/Default/ig_datamenu.css|Styles/Default/ig_shared.css|
```
# Assessment

Viewstate holds properties you change in code, any data that you bind to a control in code, and any changes that occur as a result of user interactions that were triggered with a PostBack. An example of a user interaction is a user selecting a date or moving a month in the calendar, which triggers a PostBack that changes properties of the calendar to match the user’s request.

ViewState is by default serialized and passed across page PostBacks as a hidden form field, __VIEWSTATE, that is Base64 encoded so that it is not easily readable, but not encrypted. ViewState is by default tamper-proof, however, since a hash is applied based on machine key, although this is disabled by setting the enableViewStateMac property to false (see Listing 1). ViewState can be optionally encrypted, by setting up machineKey validation (see Listing 2), but this must be done at the machine level and it uses more resources so its not recommended.

You can see all of this in https://github.com/tbbooher/utaps_for_humans/blob/master/out.txt

# Ideas

https://utapsima.afrc.af.mil/utaps-ima/Messages/confirm.htm is the url of the page that "signs in" that is so difficult.

