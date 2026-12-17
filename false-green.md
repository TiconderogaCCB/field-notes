# Checks that say everything is fine

These cost us the most, because nothing looked broken. Each one was a check that said all was well when it wasn't, or complained so often that nobody read it.

### 58. A health report is yellow every single day

**What you see:** a warning each morning, so you stop reading it.

**What it is:** parts that were switched off on purpose were reported as "unknown", which counted as a problem.

**Fix:** keep "we chose not to check this" apart from "we tried and couldn't". Only the second deserves attention.

**Basis:** seen in our project.

### 59. A check reports zero because it couldn't look

**What you see:** "0 waiting", in green.

**What it is:** the query failed, and the code turned the failure into a zero. Ours was missing a database index.

**Fix:** a check needs three answers: fine, not fine, and couldn't tell. Never turn an error into a zero or an empty list.

**Basis:** seen in our project.

### 60. Fifty new alerts and the light stays green

**What you see:** nothing, until the alerts are a day old.

**What it is:** the status looked only at how long the oldest alert had been waiting. Fifty in the last hour were all new, so all was well.

**Fix:** judge age and number separately, and show whichever is worse.

**Basis:** seen in our project.

### 61. A page has been empty since the day it shipped

**What you see:** "nothing here", which everyone takes as good news.

**What it is:** the page filters on a field that the saving code never writes. One of our monitors had the same fault: it counted `status: failed` while the records used a different field name.

**Fix:** when a query returns nothing, find the code that writes the field before you believe it. Test each page with one record that should appear.

**Basis:** seen in our project.

### 62. A "have we done this already?" check never says yes

**What you see:** the same work is done again and again. One of our session logs was summarized 28 times.

**What it is:** one program wrote a heading in one format, and another searched for it in a different format. They never matched, and neither failed.

**Fix:** let one piece of code own both the writing and the reading of a marker. Test it on the text that is really produced, not on an example typed from memory.

**Basis:** seen in our project.

### 63. A cleanup job reports success and changes nothing

**What you see:** "59,571 edges weakened" on every run, for five months.

**What it is:** the connections in a memory file were supposed to fade with age. Age was measured from the file's last save, and the file was saved constantly, so everything always looked new.

**Fix:** keep a date on each item, and change it only when that item is used. Then check a value before and after a run. A count of items touched is not proof that anything happened.

**Basis:** seen in our project.
