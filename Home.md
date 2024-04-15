# Introduction
I have been collecting records for over ten years, but only recently began trying to catalog, grade, and sell parts of my collection over Discogs. I have found there a few things I need that haven't been able to get from the Discogs.org proper. 

1. A simply table of what I am selling
2. Make easier to view and adjust prices (against market information if possible)
3. Make it easier to update grading and comments.  
4. Make it easier to compare releases when identifying a record.
  

# Implementation
My original plan was to use a discogs_client python library but I decided to switch to straight API calls. This seems to be the best way to make it scaleable. 

TBD UI Library 

# UI

Refresh <button>
Save <button>
 
## Table View

price | Artist       | Title       | CAT NO.     | Format      | media/cover | comments      | 
------|--------------|-------------|-------------|-------------|-------------|---------------|
edit  | static text  | static text | static text | static test | static text | static text   |

## edit view


|ID:               | <Link>                               |
|:-----------------|:-------------------------------------|
|Description:      | static text                          |
|Country / Year    | static text / dddd                   |
|Labels:           | static text                          | 

|                        |                                      |
|:-----------------------|:-------------------------------------|
|price                   |  currency edit                       |
|media / cover grade:    |  drop-down  / drop-down              |
|comments:               |  multi-line edit box                 |

cancel button save button







