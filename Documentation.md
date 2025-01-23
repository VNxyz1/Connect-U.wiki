# Features of the Application

**Connect-U** is a web app that allows users to plan events together and connect with each other. Below are the individual features and pages of the website explained in detail.

## Landing Page
When a user visits the site without being logged in, they can initially view some existing events on the landing page. However, to see these in detail, the user must register or log in. This can be done via the form on the landing page or through a popup on the event detail page.

<table>
  <tr>
 <td><img src="https://github.com/user-attachments/assets/8d16786c-88ce-420c-9410-8bdd9d755712" alt="Landing Page Image 1" width="200"></td>
 <td><img src="https://github.com/user-attachments/assets/081212db-dbd5-4822-abfe-197f52e6e399" alt="Landing Page Image 1" width="200"></td>
 <td><img src="https://github.com/user-attachments/assets/aca4520e-628c-4a6e-86eb-dbc4480ef554" alt="Landing Page Image 1" width="200"></td>
  </tr>
</table>

## Homepage
Once the user is registered/logged in, they will see the **For-You Page**, which displays events matching their interests and friends. [(See algorithm here)](https://github.com/VNxyz1/Connect-U/wiki/The-%22For-You%22%E2%80%90Page-algorithm). Here, they can also see a brief overview of their upcoming events.
<table>
  <tr>
 <td><img src="https://github.com/user-attachments/assets/5bbea11c-0508-4597-9456-13a2cc80f9bb" alt="Landing Page Image 1" width="200"></td>
  </tr>
</table>


## Filters
On the filter page, users can search for events specifically by applying the following filters:
- Event title
- Categories
- Tags
- Location
- Online or on-site
- Public or semi-public
- Days the event is taking place
- Allowed genders
- Allowed age group
- Whether friends created or are attending the event

They can also choose whether to sort the events alphabetically, by newest/oldest first or by event date.

On the results page, users can view events matching their search. If adjustments to the filters are needed, users can easily switch between the filter and results page.

<table>
  <tr>
 <td><img src="https://github.com/user-attachments/assets/5eb00364-39df-491b-af24-aad9e1b724da" alt="Landing Page Image 1" width="200"></td>
 <td><img src="https://github.com/user-attachments/assets/8abbfd82-63be-41a4-8383-e2de5d902a33" alt="Landing Page Image 1" width="200"></td>
 <td><img src="https://github.com/user-attachments/assets/e5c47299-de97-41c0-a5a3-7cdea461f6e3" alt="Landing Page Image 1" width="200"></td>
  </tr>
</table>

## Event Creation
Event creation is a process spread across three pages:
1. **Page 1:** Users can upload and delete an image for the event. They can choose whether the event is public (no request required, event visible to all), semi-public (request required, event visible to all), or private (not visible, attendees must be invited by the host). Users must also provide a title and up to three categories for the event. Optionally, they can add a description and tags. Tags can be selected from existing ones (filtered by frequency of use) or created as new tags.
2. **Page 2:** Users must specify the event's date, time, and location. Events can take place online or on-site. When entering the postal code, the corresponding city name is automatically filled. Users can decide whether the full address or just the city and postal code should be visible to others.
3. **Page 3:** Users can set the maximum number of participants and optional restrictions (e.g., allowed genders and age groups). After completing these steps, the event is created.

<table>
  <tr>
 <td><img src="https://github.com/user-attachments/assets/22bfc0c2-05c6-4a30-bdfd-2e0a5a386303" alt="Landing Page Image 1" width="200"></td>
 <td><img src="https://github.com/user-attachments/assets/a18af6f9-9041-4c8b-9e0f-fa3c892ed8e4" alt="Landing Page Image 1" width="200"></td>
 <td><img src="https://github.com/user-attachments/assets/0d2938c9-d642-4873-a232-cade1c973cdb" alt="Landing Page Image 1" width="200"></td>
  </tr>
</table>

## Event Detail Page
### Information
Once an event is created, it can be found on the platform. Selecting it redirects users to the detail page, which includes all key information provided by the host during the creation process. Users can also view information about the host and the participants who have already joined the event.

<table>
  <tr>
 <td><img src="https://github.com/user-attachments/assets/ce30394f-17e9-4915-bc72-17f237819acf" alt="Landing Page Image 1" width="200"></td>
 <td><img src="https://github.com/user-attachments/assets/efba2d16-8c47-41e1-a138-d8e23a31456c" alt="Landing Page Image 1" width="200"></td>
 <td><img src="https://github.com/user-attachments/assets/2b648126-bd35-44c1-89b8-69b2ff126c6f" alt="Landing Page Image 1" width="200"></td>
  </tr>
</table>

### Chat
If a user is the host or a participant of an event, they can chat with other participants in real-time in the event chat. Notifications are sent when new messages are posted, and unread messages are highlighted when entering the chat.

<table>
  <tr>
 <td><img src="https://github.com/user-attachments/assets/8e78e79f-8c41-46b0-b685-283c6493fdf6" alt="Landing Page Image 1" width="200"></td>
  </tr>
</table>

### Lists
Hosts and participants can create lists for events. These lists include items that all participants can add or remove. Participants can assign themselves to list items in real time. When a new list is created, a system message is posted in the chat.

<table>
  <tr>
 <td><img src="https://github.com/user-attachments/assets/87b88464-1721-430e-8214-d330bcf60090" alt="Landing Page Image 1" width="200"></td>
 <td><img src="https://github.com/user-attachments/assets/72fb48eb-ecd9-4694-ab8b-968a0bdc0eaf" alt="Landing Page Image 1" width="200"></td>
 <td><img src="https://github.com/user-attachments/assets/f13b3e8c-cced-4b58-b7f0-0606a6ab2b65" alt="Landing Page Image 1" width="200"></td>
  </tr>
</table>

### Surveys
Participants can also create surveys for events. These surveys allow voting on multiple options, and participants can view who voted for which option. A system message is posted in the chat whenever a survey is created.

<table>
  <tr>
 <td><img src="https://github.com/user-attachments/assets/d5b3ad06-d653-4390-970c-13767172c2ba" alt="Landing Page Image 1" width="200"></td>
 <td><img src="https://github.com/user-attachments/assets/9d54dadb-f824-4641-98cd-57ec499139ed" alt="Landing Page Image 1" width="200"></td>
 <td><img src="https://github.com/user-attachments/assets/bb0e0be7-2020-4636-9fd9-5b7439e13006" alt="Landing Page Image 1" width="200"></td>
 <td><img src="https://github.com/user-attachments/assets/0f189884-e7a1-433c-ab8e-b25b0922af7d" alt="Landing Page Image 1" width="200"></td>
  </tr>
</table>

### Join Requests
To join an event:
- For public events, users simply click the join button and are automatically added.
- For semi-public events, users must send a join request that the host must approve. The request can be canceled by the user or declined by the host, and the user can send a new request later.
Hosts receive a notification for new join requests and can manage them on the event's detail page.

<table>
  <tr>
 <td><img src="https://github.com/user-attachments/assets/7f0ec084-6dfd-4a7a-9795-04732e78d49f" alt="Landing Page Image 1" width="200"></td>
 <td><img src="https://github.com/user-attachments/assets/ef871f66-73b5-4d84-8c8f-b1034d1ef648" alt="Landing Page Image 1" width="200"></td>
 <td><img src="https://github.com/user-attachments/assets/c06c5d14-fc16-495e-9daf-910ca21fd784" alt="Landing Page Image 1" width="200"></td>
 <td><img src="https://github.com/user-attachments/assets/1214246e-f07f-4eed-b7a9-ad9c605dea79" alt="Landing Page Image 1" width="200"></td>
  </tr>
</table>

### Leaving Events
Users can leave events they have joined through the detail page. Once they leave, they are removed from any lists and polls they participated in.

<table>
  <tr>
 <td><img src="https://github.com/user-attachments/assets/21de365d-5e45-4661-94bd-faebeb65a8c0" alt="Landing Page Image 1" width="200"></td>
 <td><img src="https://github.com/user-attachments/assets/c1620315-c025-4812-b3d8-63cd029c381e" alt="Landing Page Image 1" width="200"></td>
  </tr>
</table>

## Scheduling
When the date and time of an event arrive, it is automatically marked as "Live" and labeled on event cards. After 24 hours, the event is marked as "Past" and no longer displayed in the feed. Users cannot join past events.

## Friendships
Connect-U allows users to form friendships with others. Users can generate a friendship link, displayed as a QR code or regular link. The link is valid for 5 minutes and can be scanned in person through the app. The link can also be shared. The recipient sees the user's profile and can confirm the friendship.
<table>
  <tr>
 <td><img src="https://github.com/user-attachments/assets/471fbfc0-9c39-4957-b86d-7197de7e2fe9" alt="Landing Page Image 1" width="200"></td>
 <td><img src="https://github.com/user-attachments/assets/c49f0491-31ba-48d0-a062-d4935c0ec609" alt="Landing Page Image 1" width="200"></td>
  </tr>
</table>

## Invitations
Users can invite their friends to events. After creating an event, the host can send invitations to friends who meet the event's requirements. Invitations can also be sent later via the detail page. Sent invitations are visible to the host and can be revoked. If a guest has already sent a join request to an event, this request and the invitation are automatically approved, and the user becomes a participant. Users receive a notification when they receive an invitation.

<table>
  <tr>
 <td><img src="https://github.com/user-attachments/assets/9367b26a-1239-4995-919d-9112f270a26a" alt="Landing Page Image 1" width="200"></td>
 <td><img src="https://github.com/user-attachments/assets/901001cf-d76b-4c50-b1b7-2ded2995f1ac" alt="Landing Page Image 1" width="200"></td>
 <td><img src="https://github.com/user-attachments/assets/f5b39a37-a3f4-4e03-92ce-e0a95c837829" alt="Landing Page Image 1" width="200"></td>
  </tr>
</table>

## My Events
In the "My Events" section, users can view events they have created or joined. They can also manage their join requests and invitations received from other users.

<table>
  <tr>
 <td><img src="https://github.com/user-attachments/assets/f3ade5b8-b376-4ed3-b805-e6717037576c" alt="Landing Page Image 1" width="200"></td>
 <td><img src="https://github.com/user-attachments/assets/bd9a187c-7d8e-4731-9e0b-862d93ae139d" alt="Landing Page Image 1" width="200"></td>
  </tr>
</table>

## My Area
The "My Area" section allows users to view and manage important information and data. It is divided into four areas:

1. **Profile:** Users can view and edit the profile visible to others. They can change or delete their profile picture, add pronouns and a description, and display tags (similar to event creation).
<table>
  <tr>
 <td><img src="https://github.com/user-attachments/assets/3e30d22a-505e-4606-9810-8d789e5461ec" alt="Landing Page Image 1" width="200"></td>
 <td><img src="https://github.com/user-attachments/assets/39776c07-7c73-4e6c-9e93-6ab6ab14183d" alt="Landing Page Image 1" width="200"></td>
  </tr>
</table>

2. **Friends:** Users can view and access the profiles of their friends.
<table>
  <tr>
 <td><img src="https://github.com/user-attachments/assets/ad3f5cfa-0ea8-476e-9eb1-474ad3d56d09" alt="Landing Page Image 1" width="200"></td>
  </tr>
</table>

3. **Settings:** Users can change the app's language and edit account details such as username, password, and address.
<table>
  <tr>
 <td><img src="https://github.com/user-attachments/assets/daa886dd-ab7d-44c4-90af-8a8fb18269c8" alt="Landing Page Image 1" width="200"></td>
 <td><img src="https://github.com/user-attachments/assets/7c011bfa-f2d9-4952-8309-d6d3550e7341" alt="Landing Page Image 1" width="200"></td>
 <td><img src="https://github.com/user-attachments/assets/9c75c56c-5d41-4cff-b684-b05f65bf7156" alt="Landing Page Image 1" width="200"></td>
  </tr>
</table>

4. **Information:** Users can access the app's legal information, including the legal disclosure, terms of service, and privacy policy.
<table>
  <tr>
 <td><img src="https://github.com/user-attachments/assets/afd553a9-93f4-4bbf-ab6e-935ff7e42548" alt="Landing Page Image 1" width="200"></td>
  </tr>
</table>

In the web view of the app, language selection is also available in the sidebar.


# Reflection Report

## Positive Aspects

In retrospect, several positive aspects of the project can be highlighted. A key success was the timely completion of all planned sprints. The developed application is functional and usable, which confirms that the objectives were met. Overall, the estimated time for each sprint was quite accurate, although approximately 20 additional hours per sprint were necessary in the first two sprints. The last sprint took a lot longer than anticipated, but we had already planned to invest more time into it since we had some spare time over christmas break. 

Another positive factor was the consistent and even distribution of tasks throughout the weeks, as reflected in a solid burndown chart. Weekly meetings every Tuesday provided opportunities to discuss the current status and collaborate efficiently during co-working sessions.

Team communication was also smooth and efficient. A Discord server with thematically organized channels, along with a group chat on WhatsApp, ensured clear communication and accessibility. When needed, Discord calls combined with co-working sessions were used to resolve open questions.

Working with Git proved to be highly effective, as each pull request was reviewed by at least two team members. This approach fostered active discussions and ensured high code quality. The working atmosphere was described as very pleasant, characterized by mutual sympathy, helpful collaboration, a conflict-free environment and a shared sense of humour, complemented by a strong team spirit. 

## Challenges

Despite the many positive aspects, some challenges arose, offering opportunities for improvement in future projects. One weakness was the insufficient description of tickets, which occasionally led to unclear task definitions. Additionally, time estimates for tasks were sometimes inaccurate, particularly in the division between frontend (underestimated) and backend (overestimated). However, this improved with each sprint and ultimately balanced out. 

Another issue was the insufficient time allocation for learning and implementing new technologies. For example, the implementation of the app was far more time-consuming than initially expected, since none of us had experience in app development. This led to some suboptimal results, as certain tasks could have been addressed more effectively with earlier preparation. Similarly, building our UI kit turned out to be much more effort-intensive than anticipated, requiring significant additional time. Since we implemented the app in the third sprint, it resulted in much more time than we had initially planned. 

At the beginning of the project, too many tasks were planned, resulting in a large backlog. While the remaining tasks were mostly of low priority, a more realistic initial plan could have better distributed the workload. Even though the priority of the remaining tasks was not high, it was disappointing to be unable to implement everything we had planned. 

Sprint planning was another area for improvement, as it was often done on the last evening of the sprint. This led to concentration challenges and a “last-minute” feeling. Conducting the planning earlier in the week would have been more effective.

## Conclusion

Working on the project was largely positive, with well-structured collaboration and a positive working atmosphere as key highlights. Nevertheless, the identified weaknesses provide valuable insights for improving future projects and achieving even greater efficiency. We have learned to not underestimate areas we do not have prior experience in and will research new technologies more thoroughly before deciding to work with them. Planning sprints earlier in the week would also result in the planning not being so rushed, which would also improve the ticket descriptions. 
