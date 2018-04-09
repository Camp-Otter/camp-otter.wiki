The Campaign Architecture breaks down the campaign activities that Camp Otter will be used for. This hierarchy provides the high level user requirements that the Camp Otter software system will need to support.

![amp_otter_activities-hierarchy_char](camp_otter_activities-hierarchy_chart.png)

# 0. Manage a Political Campaign

The main purpose of Camp Otter is to help a campaign team manage their campaign. The major activities that accomplish this are:

1. [Manage Campaign Finances](#1.-Manage-Campaign-Finances)


2. [Build Campaign Strategy](#2.-Build-Campaign-Strategy)
3. [Manage Campaign Activities](#3.-Manage-Campaign-Activities)
4. [Maintain Compliance](#4.-Maintain-Compliance)

## 1. Manage Campaign Finances

Funding is what allows modern campaigns to function, and boards of elections monitor campaign finances very closely. Accurate financial tracking is essential for both campaign planning and reporting purposes.

### 1.1 Manage Donations

Donations are collected from a number of sources, including checks and credit cards at fundraiser events, checks sent by mail, and online donations through payment services like PayPal and Stripe. Each donation needs to be associated with a donor for reporting purposes, and donors are usually asked for follow up donations later throughout the campaign.

### 1.2 Manage Budget

The campaign team needs to budget for events and activities, marketing materials, and other expenses through the course of the campaign. Campaign strategy, polling results, marketing performance, and other external factors should be used to set budget priorities. The budget in turn will be used to set fundraising goals.

### 1.3 Report Campaign Finances

Explicit accounting of donations and expenses are required to be submitted to boards of elections on defined dates. The information required, generally, are income and expense transactions, donor information, vendor information, and campaign account balances.

## 2. Build Campaign Strategy

Campaigning is very much a numbers game. The campaign strategy is built by surveying the election universe and determining how to best reach voters.

### 2.1 Collect Voter Information

The base of the voter information comes from publicly available voting registries. These registries provide the name and address of registered voters, as well as a voting history. Supplemental information will be added as the campaign progresses from door-to-door interactions, phone calls, electronic communications, donations, and other sources.

### 2.2 Assess Voter Sentiment

The voter information collected by the campaign can be used to identify likely donors, volunteers, and voters. This analysis helps to maximize the efficiency of outreach activities.

### 2.3 Analyze Prior Election Results

Prior election turnout is a key factor in predicting the current election turnout, and campaigning accordingly. Recent elections can also provide insight on how candidates and issues perform at specific polling locations, as well as general turnout at each location.

### 2.4 Generate Campaign Metrics

Campaign metrics are generated based off of the projected "win number" of votes and the election universe. Outreach targets are generated to guide the outreach activities and budgeting based on heuristics, assumptions, and analysis of the voter universe.

## 3. Manage Campaign Activities

Political campaigns take place on the ground, and the efforts should be coordinated as much as possible to keep the message consistent and transparent, as well as optimizing where resources are used.

### 3.1 Manage Volunteers

Volunteers make the campaign successful. The campaign team (often volunteers themselves!) need to keep track of volunteers' contact information, availabilities, skills, preferences, and contributions (for recognition!) The campaign needs to maintain good communication with the volunteers to make it as easy as possible for them to help out.

### 3.2 Manage Outreach

Outreach is the core of the campaign, connecting voters with the candidate and their platform. All outreach activities should be targeted based on the campaign metrics to maximize impact.

#### 3.2.1 Manage Canvassing

The campaign needs to define walking routes, assign volunteers, provide canvassing materials, and collect the canvassing data. Some specific canvassing scenarios are described [here](./Scenarios#door-knocking).

#### 3.2.2 Manage Phone Bank

Phone banking can use either manual or automatic dialing. In either case, the campaign needs to give volunteers clear instructions, a coordinated call list to avoid repeat calling, and a way to collect responses to questions. Phone banking scenarios are described [here](/Scenarios#phone-banks).

#### 3.2.3 Manage Mailing Campaign

Mailing campaigns can reach a large number of voters in a short amount of time. The campaign needs to generate a mailing list of targeted voters for a given mail piece and provide it to either volunteers or a bulk mail provider, depending on the campaign type.

#### 3.2.4 Manage Advertising Campaigns

Advertising campaigns can be broad or targeted - the campaign team needs to determine how to spend resources on different approaches, and in different media. The team should be able to see the full portfolio of advertising campaigns to make sure it is balanced according to the campaign strategy. Analytics data from online advertising should be integrated back into the system to factor into the campaign strategy.

### 3.3 Manage Events

Events are core public appearances for the campaign and help rally support and raise funds. The campaign team needs to work events into the overall campaign strategy, including invites, guest lists, and resource allocation (volunteers and funding). Events should have a goal such as raising a certain amount of money or reaching a certain number of voters.

## 4. Maintain Compliance

Boards of elections monitor political campaigns to ensure fair and ethical elections. There are a number of laws and regulations that govern campaign operations, and campaign teams need to keep all campaign activities in compliance.