### DB data
```
"offers": {
  "fetching": int,                                   # count of currently active GET requests for this resource
  "list": {  
    offerId: {                                       # offer.id
      "applicant_id": offer.applicant_id,
      "first_name": offer.applicant.first_name,
      "last_name": offer.applicant.last_name,
      "student_number": offer.applicant.student_number,
      "email": offer.applicant.email,
      "contract_details": {
        "position": offer.position,
        "sessional_year": offer.session.year,
        "sessional_semester": offer.session.semester,
        "hours": offer.hours,
        "start_date": offer.session.start_date,
        "end_date: offer.session.end_date,
        "pay": offer.session.pay,
        "link": offer.link,
        "signature": offer.signature,
      },
      "contract_statuses": {
        "nag_count": offer.nag_count,
        "status": offer.status,
        "hr_status": offer.hr_status,
        "ddah_status": offer.ddah_status,
        "sent_at": offer.send_date,
        "printed_at": offer.print_time,
      }
    }
  }
}

"importing": int                   # count of currently active import requests to the database
```
### View data
```
"role": string,                               # instructor or administrator
"user": string,                               # username of current user

"nav": {
  "selectedTab": string,                      # selected tab/view
  "notifications": [string]                   # unread notifications
}

"alerts": [string]                            # active alerts

"adminView": {
  "selectedSortFields": [[int1, int2]],       # int1 is an index into the list of fields used by TableMenu
                                              # int2 is the direction of the sort (-1 for down, 1 for up)
  "selectedFilters": {
    fieldIndex: categoryIndex (int)           # fieldIndex is an index into the list of fields used by TableMenu
                                              # categoryIndex is an index into the list of categories for the field
}