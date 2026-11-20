### 1. Install QuickEvent
Go to [Releases page](https://github.com/fvacek/quickbox/releases/) or use auto build from main branch (you have to be signed in) in [Actions](https://github.com/Quick-Box/quickevent/actions?query=branch%3Amain). QuickEvent is builded for:
- Linux
- Windows
- MacOS

Unofficial releases are also published at https://quickevent.cz/ with additional descriptions for non-technical users.

### 2. Set data storage `File -> Connect to database` and start with `Single file` option

   <img width="305" height="340" alt="image" src="https://github.com/user-attachments/assets/6ef8fb2e-0080-49d0-af55-018d0d444d48" />

### 3. Create a new event `Event -> Create event`

> [!TIP]
> When using `ORIS` just click `File -> Import -> ORIS -> Event` and select your event - prefilled create event dialog will show up.

   `Event ID` is mandatory - can use only small letters and has to start with letter, e.g. `quickevent_in_action_261120`. It's name of the scheme in the database.

   <img width="597" height="512" alt="image" src="https://github.com/user-attachments/assets/275f669c-feca-4645-b9f9-45500eb29d5a" />

### 4. Import or create classes and courses
> [!NOTE]
> When using `ORIS` the classes are automatically imported and courses are needed. Follow the same procedure.

Open tab `Classes` and select `Import -> Your format`

<img width="260" height="182" alt="image" src="https://github.com/user-attachments/assets/d6b3ea2e-80ee-489c-b883-2b0d94877e3c" />

Confirm dialog

<img width="305" height="145" alt="image" src="https://github.com/user-attachments/assets/d2c4cd73-710d-4c58-9b19-bcd9cb38152e" />

Both classes and courses should appear. More information about courses import [[here|OCAD courses import]].

### 5. Import competitors `File -> Import -> Text file -> Competitors CSV`
> [!NOTE]
> When using `ORIS` the competitors are automatically imported.

Prepare CSV file that follows recommended `Competitors CSV` format:
```csv
Registration (optional),Class,SI (optional),LastName,FirstName (optional),Licence (optional),Note (optional)
SKP7801,H21,8012345,Novák,Jan,A,
SKP8552,D21,2034567,Svobodová,Petra,B,late entry
TJN0601,H10,,Dvořák,Tomáš,,needs rental SI
```
> [!CAUTION]
> Class name must match with the existing/imported one.

### 6. Draw startlist
1. Set start interval - on the tab `Classes` fill in `Interval` column with start interval value, e.g. 2 for 2 minutes. For classes with free start (punching start unit) set `0` or leave empty. 

   <img width="340" height="200" alt="image" src="https://github.com/user-attachments/assets/a6e4d230-56f6-47d0-93a2-5dd855578196" />

2. Set number of vacants - there are three options:
   - `VB` - before the start field
   - `VE` - every
   - `VA` - after the start field

   <img width="293" height="225" alt="image" src="https://github.com/user-attachments/assets/b33e6a3e-ae75-47ee-a7bf-4da2bf6abe73" />

3. Set `Start` and `Last` values

    You can integrated [[Drawing tool|Drawing Tool, Vacants]]  that sets the values or use e.g. Google tables and copy&paste calculated values.

    <img width="408" height="294" alt="image" src="https://github.com/user-attachments/assets/6f31814a-305b-40d4-bb93-5a281f44228d" />

4. Draw the startlist

   Switch to `Runs` tab and click `Draw options` button.

   <img width="796" height="157" alt="image" src="https://github.com/user-attachments/assets/4e9091e7-e058-4694-bee0-a0ba074bb305" />

   Select method of your choice and click `Draw class`. You can draw all classes or single one, it depends on the selection in `Class` combobox (`---all---` in this case).

5. Manually adjust start order

   To swap the start times of two competitors, select a class and sort the table by the `Start` column (ascending) by clicking its header. Then drag a competitor's row and drop it onto the competitor you want to swap with. The two start times are exchanged; all other start times stay unchanged.
   > 💡 **Tip:** Dragging works only when the table is sorted by `Start` in ascending order and the filter field is empty.

6. Check warnings

   When a single class is selected, the table is sorted by `Start` and the filter field is empty, start times are checked and highlighted:

   - 🟥 **red** – invalid start time:
     - same start time as the previous competitor, or
     - start time is not on the class start interval (e.g. `10:03` in a class with a 2-minute interval starting at `10:00`)
   - 🟪 **purple** – competitor from the same club (first 3 characters of registration) starts right after another one from that club
   - 🟩 **green line** – a gap in the start list (vacant start time) above or below the competitor, including free slots at the beginning or end of the class

   > ℹ️ **Info:** Checks are shown only for classes with a start interval greater than 0.

   > ℹ️ **Relays:** start time of the 1st leg is highlighted 🟥 **red** when it differs from the class start time.
