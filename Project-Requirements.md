# Project Requirements

## Glossary
* **User:** A person who opens and uses the application or website. Can be registered or unregistered.
* **Registered User:** A registered user is a user of a website or mobile program who has previously signed up.
* **Guest User:** A person who visits the application or website without signing in.
* **Freelancer:** A user who takes projects in order to make money.
* **Client:** A user who upload projects to system in order to be done by freelancers.
* **Bid:** Offering a particular amount of money for a project. 
* **Rating:** An action which is done by clients and freelancers in order to evaluate both sides of the project.
* **Comment:** Comprehensive evaluation that is done by clients and freelancers in order to give an idea to other users in the system about the client and freelancer. 
* **Profile Page:** A page that contains various information about a freelancer.
* **Message System:** An embedded messaging mechanism allowing in site communication between client and freelancer.
* **Tag:** User-defined string which can be used to identify project or search for semantically related projects

## 1. Functional Requirements
### 1.1 User Requirements

#### 1.1.1 User Creation Requirements
* **1.1.1.1** Users shall be given option to login using their accounts to other services e.g. Google, Facebook, Linkedin, Github, Behance.
* **1.1.1.2** Users shall be asked to create an account, or login using 3rd party services only when they want to commit to creating a project posting.

#### 1.1.2 Freelancer Requirements
* **1.1.2.1** Freelancers shall be able to edit their profile page.
  * **1.1.2.1.1** Freelancers shall be able to add and remove default profile segments.
  * **1.1.2.1.2** Freelancers shall be able to choose the interest areas and tags they want to be notified of.
*  **1.1.2.2** Freelancers shall be able to add a project to their favorites.
*  **1.1.2.3** Freelancers shall be presented a list of recommended projects, actions of starred freelancers, clients and updates to starred tags.
* **1.1.2.4** Freelancers shall be able to integrate their account on popular portfolio services to provide up-to-date information, including but not limited to Behance, Dribbble, Github, Linkedin.
* **1.1.2.5** Freelancers shall be able to rate a project that they have completed.
* **1.1.2.6** Freelancers shall be able to pin and remove previous contracts to their account.
* **1.1.2.7** Freelancers shall be able to save and rerun a search query and shall be given an option to be notified of any new postings that correspond to said search.
* **1.1.2.8** Freelancers shall be able to filter search results down to their certain categories, tags, and budget range.
* **1.1.2.9** Freelancers shall be able to bid for a project.

#### 1.1.3 Client Requirements
* **1.1.3.1** Clients shall be able to create project postings.
  * **1.1.3.1.1** Clients shall be able to set a deadline for their project postings.
  * **1.1.3.1.2** Clients shall be able to add tags to their project postings.
    * **1.1.3.1.2.1** Clients shall be able to choose tags from a searchable list of preexisting tags for their project postings.
	* **1.1.3.1.2.1** Clients shall be able to add new (not used before) tags to their project postings.
  * **1.1.3.1.3** Clients shall be able to choose a budget range for their project postings.
  * **1.1.3.1.4** Clients shall be able to add project details to their postings using a rich text editor.
* **1.1.3.2** Clients shall be able to propose a project to a certain freelancer.
* **1.1.3.3** Clients shall be able to decide on any bid placed on their project.
* **1.1.3.4** Clients shall be able to list and unlist a project at any time.
* **1.1.3.5** Clients shall be able to contract any freelancer who placed a bid on the project.
* **1.1.3.6** 
* **1.1.3.7** Clients shall be able to pick a relevant budget range for the project from a certain list of options.

#### 1.1.4 Feedback Requirements
* **1.1.4.1** Users shall be able to comment and post feedback on the project.
  * **1.1.4.1.1** Clients shall be able to post feedback using 5-star rating for several categories, such as process, and product, also a text input for detailed elaboration.
  * **1.1.4.1.2** Freelancers shall be able to post feedback using 5-star rating for payment, communication, project specifications/description.



#### 1.1.5 User Profile Requirements
* **1.1.5.1** Users shall be able to view public profiles of other freelancers and clients.
* **1.1.5.2** Users shall be able to pin feedbacks to top of their profile.
* **1.1.5.3** Users shall be able to see recommended projects on their profile depending on their preferences.
* **1.1.5.4** Users shall be able to enable notifications on multiple channels to get notified of messages and actions related to them.
* **1.1.5.5** Users shall be provided a selection of account recovery options in case they lose access to their account.
* **1.1.5.6** Users shall use 2-Factor Authentication to prevent spoofing.


#### 1.1.6 Messaging Requirements
* **1.1.6.1** A client and a freelancer shall be able to communicate with each other through message system once a bid is accepted on the project.
* **1.1.6.2** Once the project is archived message system shall be disabled for that project until the client wants to reopen the project for further tasks.

#### 1.1.7 Search Requirements
* **1.1.7.1** Search engine shall support both basic text and semantic search using the keywords user has typed in.
* **1.1.7.2** The search engine shall provide filtering mechanism by considering the title, description etc. of the contents.
* **1.1.7.3** Search result page URL shall be shareable and recreateable across sessions and shall include the search term, and any filtering criteria that is necessary to rebuild the results page without exposing user details.

### 1.2 System Requirements

#### 1.2.1 Project Post Requirements
* **1.2.1.1** To reduce low-effort postings and spams entered title shall be compared against spam-like entries and a tooltip with a number of better suggestions shall be presented to the client.
* **1.2.1.2** While viewing the posting details, the freelancers shall be notified of any change, and any action that requires complete knowledge of the project shall be disabled.
* **1.2.1.3** A posting shall include a button to notify moderators of irrelevant, false content or malicious intent.

#### 1.2.2 Bidding Requirements
* **1.2.2.1** Previous bids with their amounts and dates shall not be visible to public.
* **1.2.2.2** The system shall notify the users upon a change in the post details.
* **1.2.2.3** In case of a change to post details, the post shall be suspended temporarily and be put in moderation queue to confirm the change.


#### 1.2.3 Recommendation Engine Requirements
* **1.2.3.1** Freelancers shall be given a recommendation of project postings that are related to their previous jobs, fields, interests and tags they prefer.
* **1.2.3.2** Clients shall be suggested of top and rising freelancers that may be interested in their posting.
* **1.2.3.3** During project posting creation, a list of successfully completed projects of similar topics shall be presented to the user to help them better specify the scope of the project.

#### 1.2.4 Payment Requirements
* **1.2.4.1** The advance payment that the client promises shall be withdrawn from their account and be held until both parties agree that the conditions to said payment is met.
* **1.2.4.2** A variety of payment options shall be offered to the client, including but not limited to credit cards, cryptocurrencies, and an in-house currency.
* **1.2.4.3** An in-house currency shall be implemented for certain operations such as promoting posts, profiles and account upgrades for certain premium features.

## 2. Nonfunctional Requirements
### 2.1. Security Requirements
* **2.1.1** A user shall be able to choose to login using accounts they own to popular services, such as Google, Facebook, Linkedin, Github, Behance.

### 2.2. Reliability Requirements
* **2.2.1** The service shall be implemented with scalability in mind. It shall be able to gracefully handle bursts of user activity using horizontal scaling.

### 2.3. Performance Requirements
* **2.3.1** The service shall respond to any operation within two seconds.

### 2.4. Usability Requirements
* **2.4.1** All string templates used throughout the service shall be translatable.

### 2.5. Accessibility Requirements
* **2.5.1** The service shall comply with [Web Content Accessibility Guidelines][1] proposed by W3C.

### 2.6. Annotation Requirements 
* **2.6.1** The system shall comply with [W3C Open Annotation Standards][2].

### 2.7. Availability Requirements 
* **2.7.1** The system shall be correspond with Android 5.0 or upper versions (70% of android devices can be included).
* **2.7.2** The system shall have a web application which supports the latest version of web browsers.



[1]: https://www.w3.org/WAI/intro/wcag
[2]: https://www.w3.org/annotation/