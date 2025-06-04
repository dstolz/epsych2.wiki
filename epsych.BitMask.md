*A bitmask is a compact, efficient way to track multiple yes/no outcomes or features at once using a single number.*

### Why Use a Bitmask?

A **bitmask** is a way to store multiple "yes/no" or "on/off" flags inside a single number. Each bit (digit) in the number represents a different property, state, or outcome. This makes bitmasks an efficient way to keep track of many things at once, using very little memory.

**Why would you do this?**

* Sometimes, you need to track several conditions or labels at once for something (like the outcome of a trial in an experiment).
* For example: Was the response correct? Was a reward given? Was the trial aborted?
* Instead of storing separate variables for each possible outcome, you can pack all of these into a single number. Each bit in that number stands for a different outcome.

**What’s good about this?**

* **Space saving:** You only need one number to store lots of "on/off" states.
* **Speed:** Computers can quickly check, set, or clear bits using simple math.
* **Combining states:** You can record that *multiple* things happened at once, not just one.

**Simple analogy:**
Imagine a row of light switches in your house. Each switch controls a different light (living room, kitchen, bedroom...). A bitmask is like writing down the on/off state of all the switches as a single string of 1s and 0s—much easier to keep track of than writing "living room: ON, kitchen: OFF..." every time.

**In practice:**
In behavioral experiments, a bitmask makes it easy to log and analyze which events or responses happened on each trial, especially when many things can happen together. This is employed in the state machine to code for trial type, hits, misses, false alarms, and any other event.

---


### How and When to Use

* **Purpose:**
  `BitMask` provides a readable way to label and extract behavioral outcomes and trial events using bitmask logic.

* **How:**
  Use `Mask2Bits` and `Bits2Mask` to convert between binary/integer and enum representations.

* **When:**
  Use when you need to extract, label, or check specific behavioral or trial event types from bitmask-encoded data.


### Example Usage

```matlab
% List all BitMask enumerations and their values
bm = epsych.BitMask.list();
bm =

Bit Index	Name
---------	----
        0	Undefined
        1	Hit
        2	Miss
        3	CorrectReject
        4	FalseAlarm
        5	Abort
        6	Reward
        7	Punish
        8	PreResponseWindow
        9	ResponseWindow
       10	PostResponseWindow
       11	TrialType_0
       12	TrialType_1
       13	TrialType_2
       14	TrialType_3
       20	Choice_0
       21	Choice_1
       22	Choice_2
       23	Choice_3
       24	Choice_4
       25	Choice_5
       26	Option_A
       27	Option_B
       28	Option_C
       29	Option_D
       30	Option_E
       31	Option_F
       32	Option_G

% Convert a mask to its constituent bits
[bits, enums] = epsych.BitMask.Mask2Bits(7);
% bits  = [1 1 1 ...]  (binary vector)
% enums = [Hit Miss CorrectReject] (corresponding enum values)

% Convert bit positions to a scalar mask
mask = epsych.BitMask.Bits2Mask([1 2 3]);  % returns 7 (1+2+4)

% Get only "Response" outcome bitmasks
bm = epsych.BitMask.getResponses();

bm = 

Bit Index	Name
---------	----
        1	Hit
        2	Miss
        3	CorrectReject
        4	FalseAlarm
        5	Abort
% Check if a value is valid
isValid = epsych.BitMask.isValidValue(4);  % true (FalseAlarm)
isValid = epsych.BitMask.isValidValue(99); % false
````
***

### Enumerated Values
| Name                | Value | Description (typical meaning in behavior)      |
|---------------------|-------|-----------------------------------------------|
| `Undefined`         | 0     | No outcome/flag set (default/none)            |
| `Hit`               | 1     | Correct detection/response                    |
| `Miss`              | 2     | Missed correct response                       |
| `CorrectReject`     | 3     | Correct rejection                             |
| `FalseAlarm`        | 4     | False alarm                                   |
| `Abort`             | 5     | Trial aborted                                 |
| `Reward`            | 6     | Reward given                                  |
| `Punish`            | 7     | Punishment given                              |
| `PreResponseWindow` | 8     | Pre-response window period                    |
| `ResponseWindow`    | 9     | Response window period                        |
| `PostResponseWindow`| 10    | Post-response window period                   |
| `TrialType_0`       | 11    | Trial type 0                                  |
| `TrialType_1`       | 12    | Trial type 1                                  |
| `TrialType_2`       | 13    | Trial type 2                                  |
| `TrialType_3`       | 14    | Trial type 3                                  |
| `Choice_0`          | 20    | Choice 0                                      |
| `Choice_1`          | 21    | Choice 1                                      |
| `Choice_2`          | 22    | Choice 2                                      |
| `Choice_3`          | 23    | Choice 3                                      |
| `Choice_4`          | 24    | Choice 4                                      |
| `Choice_5`          | 25    | Choice 5                                      |
| `Option_A`          | 26    | Option A                                      |
| `Option_B`          | 27    | Option B                                      |
| `Option_C`          | 28    | Option C                                      |
| `Option_D`          | 29    | Option D                                      |
| `Option_E`          | 30    | Option E                                      |
| `Option_F`          | 31    | Option F                                      |
| `Option_G`          | 32    | Option G                                      |

### Methods
| Method                    | Description                                                          |
|---------------------------|----------------------------------------------------------------------|
| `list`                    | Lists all BitMask names and values as a table.                       |
| `getResponses`            | Returns mask for response-related values (Hit, Miss, etc).           |
| `getContingencies`        | Returns mask for contingency-related values (Reward, Punish).        |
| `getResponsePeriod`       | Returns mask for time windows (Pre, Response, Post).                 |
| `getTrialTypes`           | Returns mask for trial types.                                        |
| `getChoices`              | Returns mask for choices.                                            |
| `getOptions`              | Returns mask for options.                                            |
| `getDefined`              | Returns all defined mask values except `Undefined`.                  |
| `getAll`                  | Returns all enumerated BitMask values.                               |
| `isValidValue(val)`       | Checks if `val` is a valid BitMask value.                            |
| `Mask2Bits(mask, nbits)`  | Converts a scalar bitmask to binary array and list of enum values.   |
| `Bits2Mask(bits)`         | Converts a binary vector or positions to a scalar bitmask.           |

