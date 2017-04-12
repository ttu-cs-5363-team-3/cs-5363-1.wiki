A "project" is something an organization needs help with. It might be an event, a request for software help--anything where an organization wants to ask for volunteers.

Note: elements with a '*' won't be in the initial (sprint 3) implementation

In VolunteerMe, a Project consists of
1. **Project name (required)**
    * Must be unique among all the organization's projects; otherwise volunteers will have trouble finding the correct one
1. **Description (required)**
    * Tells what the project is about
1. ***Location**
1. **Start date (required)**
1. ***Start time (optional)** (Projects that aren't tied to events won't require a time)
1. **End date (required)**
    * Must not be earlier than the start date
1. ***End time (optional)**
    * If the project is for a single day, this must be later than the start time
1. **Number of volunteers needed (required)**
1. **Maximum number of volunteers (optional)**
    * Some events can only make use of so many volunteers
1. ***Skills needed (list; optional)**
    * At this point this list will be free-form, but in the future we might define some common ones (or let organizations define specific skills)
    * A future enhancement would be to tie the skills to the volunteer numbers (e.g. we need 3 set-up people, 4 booth attendants, and 3 to help take things down)
1. ***Causes (list; optional)**