# Project Requirements

## Glossary
* **Registered User:** A registered user is a user of a website or mobile program who has previously signed up.
* **Guest User:** A person who visits the application or website without signing in.
* **Freelancer:** A user who takes projects in order to make money.
* **Client:** A user who upload projects to system in order to be done by freelancers.
* **Bid:** Offering a particular amount of money for a project. 
* **Rating:** An action which is done by clients and freelancers in order to evaluate both sides of the project.
* **Comment:** Comprehensive evaluation that is done by clients and freelancers in order to give an idea to other users in the system about the client and freelancer. 
* **Profile Page:** A page that contains various information about a freelancer.

## 1. Functional Requirements
### 1.1 System Requirements
#### 1.1.1 Search Requirements
- Search engine shall support both basic text and semantic search using the keywords user has typed in.
- A user shall be able to filter search results down to their certain categories, tags and budget range.
- Search engine shall support basic operations, including but not limited to, exclusion operator as in `-keyword`, filtering by field values using `>`, `<`, `>=`, `<=`, `=` comparison operators.
- Search result page URL shall be shareable and recreateable across sessions, and shall include the search term, and any filtering criteria that is necessary to rebuild the results page without exposing user details.
- A user shall be able to save and rerun a search query and shall be given an option to be notified of any new postings that correspond to said search.


#### 1.1.2 Project Post Requirements
- During post creation, a user shall be able to add/remove tags from a searchable list, which includes a list of tag recommendation based on the project title.
- A user shall be able to pick a relevant budget range for the project from a certain list of options.
- To reduce low-effort postings and spams entered title shall be compared against spam-like entries and a tooltip with a number of better suggestions shall be presented to the user.
- While viewing the posting details, if any changes occur, the user shall be notified of the change and any action that requires complete knowledge of the project shall be disabled.
- A client shall be able to create a project posting without creating an account beforehand, but shall be asked to create an account if they want to make the post public.
- A posting shall include a button to notify moderators of irrelevant, false content or malicious intent.

#### 1.1.3 Bidding Requirements
- Previous bids with their amounts and dates shall be visible to public.
- If, while a freelancer is placing a bid on a project, the details of the project posting is changed by the client, the bidder shall be notified and the bid and the project post shall be suspended temporarily to ensure fair use and discourage malicious edits.
- A client shall be able to contract any freelancer who placed a bid on the project.


#### 1.1.4 Recommendation Engine Requirements
- Freelancers shall be given a recommendation of project postings that are related to their previous jobs, fields, interests and tags they prefer.
- During project posting creation, a list of successfully completed projects of similar topics shall be presented to the user to help them better specify the scope of the project.

#### 1.1.5 Payment Requirements
- To protect both parties from abuse, once both parties agree on the bid, if client offered a certain amount of advance payment, that amount shall be withdrawn from the client's account and be held until both parties agree that the conditions to said payment is met, then be transferred to the freelancer's account. If any event occurs such that the contract is cancelled, the withdrawn amount shall be returned back to the client.
- A variety of payment options shall be offered to the client, including but not limited to credit cards, cryptocurrencies, and an in-house currency.
- An in-house currency shall be implemented for certain operations such as promoting posts, profiles and account upgrades for certain premium features.

### 1.2 User Requirements

#### 1.2.1 User Creation Requirements
- A user shall be able to use OAuth 2.0 Protocol to sign up and login with other accounts they may own for popular services to reduce friction during user conversion as much as possible. These services shall include, but not limited to, Google, Facebook, Linkedin, Github, Behance.
- A user shall be asked to create an account, or login using 3rd party services once they want to commit creating a project posting.

#### 1.2.2 Freelancer Requirements
- A freelancer shall be able to customize their profile page, add and remove default profile segments, choose their interests and tags they want to be notified of.
- A freelancer shall be able to add a project to their favorites.
- A freelancer shall be able to view public profiles of other freelancers and clients
- A freelancer shall be presented a list of recommended projects, actions of starred freelancers, clients and updates to starred tags.
- A freelancer shall be able to integrate their account on popular portfolio services to provide up-to-date information, including but not limited to Behance, Dribbble, Github, Linkedin.
- A freelancer shall be able to rate a project that they have completed.
- A freelancer shall be able to pin and remove previous contracts to their account.

#### 1.2.3 Client Requirements
- A client shall be able to create project postings with a certain deadline, a list of tags, a budget range, and be presented a rich editor to fill in project details.
- A client shall be able to propose a project to a certain freelancer if they choose to.
- A client shall be able to decide on any bid placed on the project they have created.
- A client shall be notified and warned of destructive changes if they want to change a detail of the posting.
- A client shall be able to list and unlist a project at any time. Following these changes all participating parties shall be notified.
- A client shall be suggested of top and rising freelancers that may be interested in their posting.

#### 1.2.4 Feedback Requirements
- A client shall be able to comment and post feedback on the project. This feedback shall include 5-star rating for several categories, such as process, and product, also a text input for detailed elaboration.
- A freelancer shall be able to post feedback on the project to using 5-star rating for payment, communication, project specifications/description.
- Both parties may be presented an checkbox to show if they both enjoyed working together and/or would want to work again.


#### 1.2.5 User Profile Requirements
- A user shall be able to pin feedbacks to top of their profile.
- A user shall be able to see recommended projects on their profile depending on their preferences.
- A user shall be able to enable notifications on multiple channels to get notified of messages and actions related to them.
- A user shall be provided a selection of account recovery options in case they lose access to their account.
- A user shall be use 2-Factor Authentication to prevent spoofing.

#### 1.2.6 Messaging Requirements
- A client and a freelancer shall be able to communicate with each other once a bid is accepted on the project.
- Once the project is archived messaging shall be disabled until the client wants to reopen the project for further tasks.

## 2. Nonfunctional Requirements
### 2.1. Security Requirements
- A user shall be able to choose to login using accounts they own to popular services, such as Google, Facebook, Linkedin, Github, Behance.

### 2.2. Reliability Requirements
- The service shall be implemented with scalability in mind. It shall be able to handle gracefully handle bursts of user activity using horizontal scaling.

### 2.3. Performance Requirements
- The service shall respond to any operation within two seconds.

### 2.4. Usability Requirements
- All string templates used throughout the service shall be translatable.

### 2.5. Accessibility Requirements
- The service shall comply with [Web Content Accessibility Guidelines][1] proposed by W3C.

### 2.6. 3rd Party Service Integration Requirements
- A list of services shall be supported for OAuth 2.0 Authentication to simplify login and register routines as much as possible. This list includes but not limited to Google, Facebook, Linkedin, Github, Behance.

[1]: https://www.w3.org/WAI/intro/wcag