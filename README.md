# Help Desk Lab: Troubleshooting a Laptop That Can't Connect to Wi-Fi

## Scenario
A user (Marius) submitted a high-priority ticket: his laptop in Office 2 couldn't connect to the CorpNet wireless network. My job was to take the ticket, find the cause, restore his connection, and document the fix.

## Tools Used
- **Issue Trax**: ticketing system
- **Windows 11**: user's laptop (domain account, CorpNet.local)
- **Windows Settings**: Network & internet / Wi-Fi
- **Google Chrome**: connectivity check
- **CompTIA lab simulation environment**

## Skills Demonstrated
Ticket triage, professional user communication, network troubleshooting, Wi-Fi configuration, connectivity verification, ticket documentation and closure.

---

## Walkthrough

### Step 1: Review the ticket
Ticket #25, "Can't connect to Internet," was assigned to me. Key details:
- **Reported by:** marius@corpnet.com
- **Issue:** can't connect the laptop to the CorpNet wireless network
- **Priority:** High, due 12/15/2026
- **Device:** Laptop in Office 2

![Open tickets in Issue Trax](images/Screenshot__1663_.png)
![Ticket #25 details](images/Screenshot__1664_.png)
![Ticket contact and device info](images/Screenshot__1665_.png)

### Step 2: Acknowledge the user
Before touching the laptop, I commented on the ticket so Marius knew help was on the way: *"Hi Marius, I'm really sorry to hear that, I'm going to take a look at your laptop now. Thank you for your patience."*

![Acknowledgment comment](images/Screenshot__1666_.png)

### Step 3: Locate the device
I went to Office 2 and selected the laptop listed on the ticket.

![Laptop in Office 2](images/Screenshot__1667_.png)
![Laptop close-up](images/Screenshot__1668_.png)

### Step 4: Check the network status
I signed in and opened **Settings > Network & internet**. The laptop showed **Not connected**, and the **Wi-Fi toggle was Off**.

![Laptop desktop](images/Screenshot__1669_.png)
![Network & internet: not connected, Wi-Fi off](images/Screenshot__1670_.png)

### Step 5: Find and fix the cause
I inspected the laptop and found the physical **wireless switch** had been turned off. I turned it on, and Wi-Fi showed **On** in Settings again.

![Laptop before the fix](images/Screenshot__1671_.png)
![Wireless switch on the laptop](images/Screenshot__1672_.png)
![Wi-Fi now On](images/Screenshot__1673_.png)

### Step 6: Connect to CorpNet
Under **Wi-Fi > Show available networks**, I selected **CorpNet** (secured) and clicked **Connect**. Settings confirmed **Connected, secured**.

![CorpNet in the available networks list](images/Screenshot__1674_.png)
![Connected to CorpNet](images/Screenshot__1675_.png)

### Step 7: Verify internet access
I opened Chrome and ran a Google search to confirm the connection worked end to end.

![Google search loading](images/Screenshot__1676_.png)

### Step 8: Document and close the ticket
I added a resolution comment explaining the cause and the fix, then set the ticket status to **Closed**.

![Resolution comment](images/Screenshot__1677_.png)
![Ticket closed](images/Screenshot__1678_.png)

---

## Results
- Resolved a high-priority connectivity ticket on the day it was due
- Identified the root cause (wireless switch turned off) and restored the user's Wi-Fi connection
- Verified the fix with a live internet test before closing
- Kept the user informed and documented the cause and resolution on the ticket

## What I Learned
- Check the simplest causes first: Wi-Fi toggles and physical wireless switches are easy to miss.
- Acknowledge the user right away; it sets expectations and builds trust.
- Always verify the fix (browse a site) before closing a ticket.
- A clear resolution note helps the user and future technicians if the issue returns.
