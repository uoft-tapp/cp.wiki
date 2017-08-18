## Offers Model
```
offers[offer.id] = {
      applicant_id: offer.applicant_id,
      first_name: offer.applicant.first_name,
      last_name: offer.applicant.last_name,
      student_number: offer.applicant.student_number,
      email: offer.applicant.email,
      contract_details: {
        position: offer.position,
        sessional_year: offer.session.year,
        sessional_semester: offer.session.semester,
        hours: offer.hours,
        start_date: offer.session.start_date,
        end_date: offer.session.end_date,
        pay: offer.session.pay,
        link: offer.link,
        signature: offer.signature,
      },
      contract_statuses: {
        nag_count: offer.nag_count,
        status: offer.status,
        hr_status: offer.hr_status,
        ddah_status: offer.ddah_status,
        sent_at: offer.send_date,
        printed_at: offer.print_time,
      },
    };
```