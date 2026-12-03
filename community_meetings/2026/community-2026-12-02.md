---
title: NumPy community meeting
tags: [NumPy]

---

# 2026-12-02 NumPy community meeting

- Time: 18:00 (6:00 pm) UTC
- [NumPy community events calendar](https://scientific-python.org/calendars/)
- Join via Zoom at https://numfocus-org.zoom.us/j/83278611437?pwd=ekhoLzlHRjdWc0NOY2FQM0NPemdkZz09 (To dial in, find your local number: https://numfocus-org.zoom.us/u/kekDGNWmRa.)
- [Community meetings notes archive](https://github.com/numpy/archive/tree/main/community_meetings)
- [Triage meetings notes archive](https://github.com/numpy/archive/tree/master/triage_meetings) and [new meetings agenda](https://hackmd.io/68i_JvOYQfy9ERiHgXMPvg)
- [Documentation team meetings notes archive](https://github.com/numpy/archive/tree/main/docs_team_meetings)


**Code of Conduct** 
All attendees of NumPy community events must adhere to the NumPy Code of Conduct (https://numpy.org/code-of-conduct/). 
If you see violations, take a screenshot, intervene in a respectful manner, and report it to the CoC Committee via email. For more information, refer to the Reporting Guidelines section on https://numpy.org/code-of-conduct/.

**Present:** Matti, Nathan, Tyler, Chuck, Inessa, Maanas, Joren, Sam, Evgeni, Iason

## Follow-up from previous meetings / discussions

- (Sayed) https://github.com/numpy/numpy-simd-routines/ Testing unit and collecting worst cases.
   https://github.com/seiko2plus/numpy-simd-routines/blob/669b906b4acd3a2580337e63675e76412cddc289/doc/testing/index.md
   Worst cases book (cvs) can not be part of the repo since numpy is going to use numpy-simd-routines as a submodule which is going to increase its size. So I suggest storing worst cases in https://github.com/numpy/archive, Can I?
   `numpy/archive` is not an option here. So creating a new repo and transfer owner later or maybe gitlfs
   Ref: https://github.com/numpy/numpy-simd-routines/pull/11
        https://github.com/numpy/numpy/pull/29699

## New topics


- Inessa: https://github.com/numpy/numpy.org/issues/913
  - Update on JWST – detection of carbon dioxide in an exoplanet atmosphere WASP-39 b - Anastasis Georgoulas and I meeting with Adina Feinstein from the research team, Anastasis will lead the case study write-up.
  - https://github.com/numpy/numpy.org/issues/263 - unified search with Pagefind. See comment: https://github.com/numpy/numpy.org/issues/263#issuecomment-6101476790

- Nathan:
  * np.unique speedups: https://github.com/numpy/numpy/pull/33433
  * np.vstr scalar for StringDType: https://github.com/numpy/numpy/compare/main...ngoldbaum:numpy:stringdtype-vstr-scalar?expand=1

- (Iason) Support ND-list input in np.trim_zeros https://github.com/numpy/numpy/pull/33462

- (Iason) Draft for np.sinc ufunc https://github.com/numpy/numpy/pull/33388


### Let's connect and keep the conversation going!


Please enquire in a meeting or via email how to join the NumPy contributor community on **Slack**.

Sign up to the NumPy **mailing list**: mail.python.org/mailman/listinfo/numpy-discussion

Subscribe to the NumPy **YouTube** channel: https://www.youtube.com/c/NumPy_team

Follow us on **LinkedIn**: https://www.linkedin.com/company/numpy/

---
Remember to archive this file by committing it to [github.com/numpy/archive/community_meetings](https://github.com/numpy/archive/tree/main/community_meetings)
