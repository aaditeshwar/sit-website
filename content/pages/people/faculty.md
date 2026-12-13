---
title: "Faculty"
route: "/people/faculty"
description: "Core, joint, associated, adjunct and visiting faculty of SIT, IIT Delhi."
review: "data in data/people/faculty.csv"
---

# Faculty

```yaml highlight
- kicker: Now hiring
  title: Core faculty
  text: "After years as a hub of applied computing research and translation for real-world interdisciplinary challenges, SIT is now hiring core faculty to push its agenda of societal impact further. We are looking for candidates in the school's focus areas, including but not limited to:"
  note: "SIT will also consider outstanding candidates with demonstrated excellence in other areas of applied computing."
  deadline: "31 December 2026"
  cta_label: Apply on the IITD jobs portal
  cta_href: "https://home.iitd.ac.in/jobs-iitd/"
  areas:
    - "Cybersecurity (system security and cyber forensics, cryptographic systems and cryptanalysis, biometrics, hardware security, information privacy and security)"
    - "Computing for sustainable development and bridging the digital divide"
    - "Scalable systems and Digital Public Infrastructure"
    - "Digital healthcare, software and hardware for medical applications"
    - "Sustainable and energy-conscious computing"
    - "Assistive technologies and human–computer interaction"
    - "AR/VR, multimedia, and AVGC (animation, visual effects, gaming and comics)"
```

Today most faculty hold **joint** or **associated** appointments alongside their home departments at IIT Delhi, and are joined by **adjunct and visiting** faculty from AIIMS, Microsoft, STMicroelectronics, UMBC and elsewhere. Filter by thrust area to find people working on what interests you.

::people{source="faculty" filter="active=TRUE" group_by="category" group_order="joint,associated,adjunct-visiting" filters="thrust_areas" search="true"}

## Former faculty

::people{source="faculty" filter="active=FALSE" layout="compact" collapsed="true"}
