The outreach app collects lists of voters based on criteria and manages survey data input, as well as exporting the
lists for field use.


## Outreach Contact
An `OutreachContact` represents a planned or actual contact between a `Person` and the campaign.  This is the core
model of the app because it models the basic real-world interaction.

## Outreach List
The `OutreachList` class is the base class for storing and handling collections of `OutreachContacts`.  It is used to
generate walk lists and call lists to be used in the field.  An `OutreachList` can be used to conduct a `Survey`.

## Survey Question


## Survey Response
A `SurveyResponse` combines with an `OutreachContact` event to collect information about a particular `SurveyQuestion`.
A single `OutreachContact` can have multiple `SurveyResponses`.