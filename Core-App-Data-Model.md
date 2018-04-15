The core Camp Otter application defines the basic building blocks of a campaign model, and is the framework for the functionality in other apps. There are two core model components: **People** and **Elections**.

![core_model_diagram](D:\Code\Camp Otter Project\project-wiki\core_model_diagram.png)

### People

People interact with the campaign in various different ways (e.g. donor, voter, volunteer), and one person may exist in multiple contexts. The `core.models.Person` class is the place in the data model that corresponds to the real-life person. As such, it contains basic information that is relevant in all contexts. The `core.models.ContactPhone` and `core.models.ContactEmail` classes allow one `Person` to have multiple and flexible contact methods associated with them.

#### Places

In the Camp Otter model of the world, Places are containers where People can be reached by mail or in person. Multiple People can reside at one Place. The `core.models.Place` class stores mailing and location information in its table.

### Elections

Elections are why Camp Otter is being built. In this model, Elections are viewed as a moment in time where Ballot Questions are asked, and the choices are Campaigns.

#### Ballot Questions

A collection of Ballot Questions make up a ballot that is given to a voter at a polling place. In the Django model, a ballot will be represented by a set of `core.models.BallotQuestion` objects, implemented with a many-to-many relation with a future Camp Otter polling place object. In terms of decision making with elections, the Ballot Question is the core component.

#### Campaigns

For most Camp Otter usage, the `core.models.Campaign` object will be a high level container for campaign activities. The `Campaign` object is also used to represent a ballot choice for a `BallotQuestion`, because conceptually every choice for a ballot question has some campaign working behind it. Actual vote counts are tracked at the `Campaign` object level.

In a practical election scenario, a campaign would use Camp Otter to build their full campaign structure within the system, and would enter in their competitors as other `Campaign` objects for the `BallotQuestion` without the full detail.

#### Campaign Staff

The `core.models.CampaignStaff` object links `People` to a `Campaign`, with details about the relationship (e.g Candidate, Treasurer, Volunteer). The full campaign team can be accessed by returning the `Campaign.campaignstaff_set` in Django.