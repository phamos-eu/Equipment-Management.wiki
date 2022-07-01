# Equipment usage, Maintenance and Scrap Management within erpnext system.
### Security personnel use equipment which is associated with a RFID. Equipment is tracked in various locations/rooms which also have an associated RFID. Problems observed with any of the equipment is raised and tracked within the system. This management is being done using erpnext.

## Current Landscape.
### Frappe cloud and Development/Test environments are yet to be created. 
Although Bitbucket was recommended initially but for the start, Issue management would be done via Github. Documentation would be maintained within Git wiki as along with Issues for which Pull Requests will be generated. Going forth, Jira might be utilized for Epics or stories/feature development. This was also suggested.

## Development Plan
1. Assets that exist within standard erpnext have been cloned as Equipment doctype. This is because Equipment accounting is not needed which is mandatory in case of Assets. Items created as an Equipment does not have Stock entry (Maintain Stock unchecked)

2. Every Equipment maintained within the system will have its log trace within 'Equipment Ledger' doctype. It will include Filters for Date range and by equipment. This ledger will have following fields:
* Posting Date
* Location - The room where the equipment is currently placed in.
* Status
* Voucher Type
* * RFID Trace
or if its a manual movement
* * Scrap
* * Maintain
* * Loan
* * Send to Repair

3. Equipment status:
* Working
* Not Working

4. Like Asset Movement, Equipment moving across various rooms will be tracked. Also From Actions button, various options to 'Maintain', 'Report a problem' etc. will update Ledger as well as Equipment status.

## Cases/Workflow:
1. Equipment status: Working and No problem reported.
Color = Green
2. Equipment status: Working and Problem reported.
Color = Orange
3. Equipment status: Not Working and Problem reported
Color = Red