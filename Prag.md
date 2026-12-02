15:24

Yeah, please go ahead and introduce yourself. Yeah, sure. So I am Pragya, and I have overall 6 years of experience.

15:24

Total 6 years of experience. Mm-hmm. Mostly it is into full stack plus AI. Okay. And I started my career with FactSet as a software engineer. There I worked on front end and back end both. In the front end, I used React and Vue.js there, and in the back end side, I used, uh, Python there. Python, okay. Yeah. After that, I moved to HappySoft, and there I joined as a senior software engineer, and my main stack there was Fullstack plus GenAI plus AWS. At that time, actually, GenAI came. Uh, there actually I was leading a team, and I was leading a product as well. So that product is called as HappySearch. Uh, so you know, like in Flipkart, Amazon, we see this search bar even in the documentation also. So to build that, normally people do use Elasticsearch and Lucene. And to build that, actually company needs a big team, so and big effort is there. So Huppy Search was there to replace that part. Actually, that could be integrated.

15:25

That could be integrated within 5 minutes only. Uh, so our search was actually better than the currently, uh, leading company Algolia. Mm-hmm. So yeah, and currently I'm working at ADP as a senior member technical, and here I'm, my stack is same, one stack and JNAI and AWS. Okay. And also for the GenAI, we are using Python language. Mm-hmm. And then, uh, here I'm working on two projects. One is called as Enterprise Search, another is called as API Central. Enterprise Search is actually like in, uh, mobile, we see this, uh, Play Store and App Store. Correct. So like that, ADP built a product called as App Store, which will be, uh, a platform for B2B people only. If a business is, uh, wanted to register a product for another business, then they can register their product, product to App Store. So first, uh, in that product, I was working on a product called as Enterprise Search.

15:26

a product called as Enterprise Search. So, Enterprise Search means like it is the in-house search product for ADP. First, it is integrated to all the App Stores, and then they are integrating it to all their in-house, I mean, whatever the product they have, and they it is in the pipeline that if everything will be good, then they will sell that product as well to other company as a service. And then second is API Central. So, API Central means actually, yeah. So, ADP is a payroll company, so it serves the payroll of a lot of companies, and in that process, it gains a lot of data of those companies. And it stores all of those data in an organized manner, and company normally don't want it to store and manually manage that data, but they wanted that data. So, they purchase those data through APIs from the ADP. So, API Central is the main hub where we are storing their

15:27

Main hub where we are storing their data, organizing their data, and giving it back to them. So that is the product called as API Cent. So I know you have built an, uh, RAG search platform, right? Can you explain me the end-to-end process, like how did you get the data, like what all things were in place? Sure. So, uh, in the enterprise search, I implemented the track search platform. So first we are getting data from the MongoDB collection as all the, um, those app stores data are already in the MongoDB, and we also support PDF as well. So we are first collecting the data from the MongoDB, and then if it is PDF or anything, uh, we are extracting the text and then we are chunking it. And after chunking, then we are sending, I mean, converting it to embedding, and we are storing embedding and metadata in the Pinecone vector. Pinecone, okay. Yeah. Vector DB. Yeah. Okay. In the vector DB.

15:28

Yeah. Okay. In the vector DB. And from there, we are searching. Like when we are searching, we are changing our query to embedding and then we are doing the similarity search from there. So for embedding, like what models did you use? Like was it on-prem or you are using any making any API calls to any other providers? Uh, I think we are making a API call to other providers, but I am fully not sure because we are using some in-house product called as Cortex. So in top of, I mean, from there only we are getting those models and everything. Okay. So, uh, so what happens if you change the model? For example, you trained your data, right, using one model, and using the same model, you can retrieve it. Correct? So what happens if, uh, change the model? Like next time when you get the data, uh, and you use an embedding models and that

15:29

you use an embedding models and that embedding model got updated. But when you try to retrieve, you switch the model. So what will happen if you switch the model? Yeah, that's a good question actually, but I think it won't perform that much well because maybe they are using the same technique to generate the embedding, but there should be some logic difference between them. So I don't think it will perform that much good as before because we are training with one model, we are retrieving with one model. If we are updating that part, I think we should update the embeddings in our vector DB as well when we are planning to switch to another model. Okay. Have you done any troubleshooting process in RAG? Say suppose the first time user prompt

15:30

Uh, user prompts and it get an accurate, but down the line, you know, you started seeing the data is not accurate. Mm-hmm. So how do you fix those issues, the accuracy of the data? Mm. So what is the, uh, method you use to make sure that, you know, your, uh, I mean the whatever the, uh, when you retrieve shouldn't be, uh, more of hallucination? Mm-hmm. So how do you reduce the hallucination? Mm. So first for we did, we faced that part actually. Uh-huh. So first what we did, uh, whatever the data we are getting from the, I mean, Pinecone VectorDB side, we first match that data again with our query. Like whatever data we are getting, uh, from that embeddings, we matched, uh, again with our queries embedding. So in that process, we re-rank those results because, uh, maybe it is giving us 10 results.

15:31

Maybe it is giving us 10 results, but maybe the what, what user is thinking, it is on the lower one, like 9th or 10th one. So we re-rank that part because at, with re-ranking, LLM will treat it in a better way on the whatever in the first, it will give importance to that. Um, so in that process, uh, a lot of hallucination was gone. And, uh, also we did one thing after that as a enhancement, Mm-hmm. like, um, whenever user is sending a query, at that time, maybe user writing it randomly and it didn't, I mean, prompt is not wellly structured. So from that prompt, we generate 2 to 3 re-prompt, Mm. uh, which will be wellly structured and which will be similar to, I mean, which will be according to our system only. So with better prompt, we got the result. Okay, so what will happen like, uh, the...

15:32

Happen like, uh, the when you retrieve something and I mean, it's a similar question, instead of hallucination, like it's not giving an accurate, uh, result from the same document. So how do you troubleshoot that? Okay. So you have one PDF file and you have all the information in that PDF file. So when you, some user prompts that, okay, he needs some information from that PDF, uh, it'll give only partially, but not 100%. So how do you make sure that, you know, the data is coming 100% from the same PDF? Mm-hmm. Mm, yeah, uh, for that, with one thing, I, I don't know, like, how to fix with re-ranking we can use here. Same thing, reprompting also we can use here. And, uh, also we can, whenever we are getting data, we should observe the data, like we should keep, keep a agent observer which will, uh, observe the response. If response is not good, then we'll observe that part and it, uh-

15:33

We'll observe that part and it maybe we can do a loop also. Like if answer is not good, go again and search and give us the result. Otherwise, repeatedly we can check the logs like why this is failing or why, I mean, we can mark the pattern there. And according to that pattern, maybe we can do some improvement in our code. Okay. And how do you make sure like chunk size, do you know like how do you select the chunk sizes? Uh, actually And overlap? So, I mean, for MongoDB, initially saying we didn't wanted the chunk sizes because everything is short actually. One paragraph kind of thing was there. So, for that, we used some partially chunking. And for the PDF side, we used the chunking parts. And for that, like when it is retrieving, we choose some chunk size, but it is

15:34

We choose some chunk size, but it is not like, uh, let's say chunk size is 500. So, we can do it like 500, 500, 500, but it will cut down. So, first we thought of overlapping one, like 550, let's 0 to 500, 450 to 950, like that, uh, we chose. After that, we thought that, uh, why should we go like that? But, uh, we can do recursive ways so that nothing will be cut in between. Like, uh, there, let's say there is a entire PDF. That PDF consists of a lot of paragraphs. Correct. So, we chunk it like, uh, PDF will divided into a lot of paragraphs. So, that paragraph, if this paragraph size is greater than 500, then chunk it. If it is not greater than 500, then convert it to embedding and then go. And, uh, if it is greater than 500, we chunk it into sentence size. And if sentence size is too much long, which will be a rare

15:35

is too much language, it will be a rare scenario. In that case, we consider spaces like words. Okay. And do you have any number in mind like how much you used or what could be the number? We used around 500. 500, yeah, that's the one. I mean, sometimes it differs, actually. It is not hardcoded. Correct. Yeah. So, but when it is not required, we keep that. Yeah. Uh, can you explain me about hybrid search? Yeah. Sure. Yeah. Uh, so hybrid search means like if keyword search and vector search both are there, then that is called as hybrid search. If you want in depth, like Yeah, yeah, please go ahead, yeah. Uh, so in this enterprise search only, we implemented that. So, in enterprise search, first we did with keyword search. So, with keyword search, it was

15:36

So with keyword search, it was like we are getting all the data that is also built over Lucene and um, so Lucene go and search if Apple, we are searching for Apple, then it will give us Apple only. And one to two keywords difference it could consider, but meaning based it cannot do. And for this uh, VectorDB, it will give us the result, uh, which will be similar, like apple, oranges, or other fruits, banana, it will give us like that. So, uh, first, uh, to implement hybrid search, what we did, whatever the data we are getting from Elasticsearch, I mean, Lucene side, and whatever the data we are getting from Pinecone side, we merge that two documents, and again during re- re-ranking, we match that and we re-rank those results. So accordingly we got the answers. And then we actually figured out that Pinecone and also MongoDB Atlas, I'm thinking, but Pinecone is giving both the things.

15:37

giving both the thing simultaneously. If you will enable that part, I mean some key, I mean some setting was there. So if you will enable, in that same DB only it is supporting vector search and I mean keyword search. So with that also you can do. Okay. But most of the times we I mean preferred that first methods only. So why would you use LangGraph instead of LangChain? Actually, LangGraph means I mean LangGraph is the raw form actually. Over that only LangChain is created. Not completely, but it uses those functionalities. So if we are doing the agent orchestration part in which we have lot of nodes and we don't know the flow, like from which agent to which agent it will go, from which agent to which tool it is called and maybe it is on the circular manner or some different kind of loop is.

15:38

or some different kind of loop is going on. So in that part, we can, I mean, LangGraph would be better because it supports the graph structure only. So because of that, we can. So have you did any agentic solution, implemented any agentic solution? Uh, what were they like? Yeah, actually I did two personal project and actually I did multiple personal project, but yeah, I am going one by one. Yes. So one is called as talent rider. So that means when let's say a product owner or a manager is creating one ticket and he or she is looking like who is the best suited employee for that, because they don't, didn't have that much technical knowledge. Um, they have the product knowledge, but on which part they, I mean, which employee is working, they might not know. So for that, uh, they will get a suggestions of

15:39

They will get a suggestions of employees. So, like, if they will enter the ticket number or ticket description or any skill set also, it will show, like, uh, to who is- which employee would be the bet- would be better for this ticket and why he or she would be best. So to implement that part, what I did, so I connected, uh, Jira MCP to our agent. So it will go and fetch, uh, it is on the project basis. Yeah. I didn't implement it on the organization basis. Organization basis is also possible, but our, in our ADP, it was morely on the project. Yeah. So, uh, it will go and, uh, it will search, I mean, first it will retrieve all the data of a employee, Correct. uh, from Jira. So then it will summarize like what, what skills, which skill this employee is good at, what things he or she did solve in past last 6 months or 1 year. So accordingly, it will keep a summary of that.

15:40

It will keep a summary of that Hmm. uh, employee. So when, um, this, uh, I mean, someone will search according to ticket number, it will go and fetch that ticket and retrieve the summary, and it will do a similarity search and find out, uh, which employee is best for why. And another thing I did is, actually this one, Talent Radar was my personal project, but our manager liked it, so it is used by our ADP. Yeah. So, uh, what are the agent loop problems? Can you just give some high level, what could be the problems if we use an agent loop? Agent loop? Yeah, agent loop. Uh, okay. Like if we are calling multiple agents like that, Mm-hmm. Yeah. what would be the problem? Yes. Okay. Uh, yeah, sometimes, um, actually if we are calling agent or tools or anything, if we are calling some

15:41

Or anything if when you are calling, sometimes it goes into infinite loop. Yes. So for that, we should, uh, keep a max number of iteration so that it would be terminated if it is going on. And, uh, second, um, let's say a agent or tool didn't complete on, that is first what I tell, like agent 1 going to agent 2, agent 2 going to agent 1, agent 1, like a circular kind of situation. Uh, but second is, let's say agent 2 is not giving us any result. It is searching something and it, uh, it is not returning anything. Mm, so, uh, it is not ending. So in that case also, uh, it will go for a indefinite time. So for that also, uh, we can make sure it should, I mean, from the code perspective, we should make sure that it should give us some result. Otherwise, we can for whenever we are calling a agent or tool, we should give a timeout, like if it is not there, not giving any result.

15:42

Not there, not giving any result. Right. We return some, uh, random response like our structure. Um, let me think if anything is there. I think those two. If you use any, uh, security best practices like while building these agents, so what are those if you have used? Security based, actually I didn't used. Okay. What is prompt injection? Give some examples. Prompt injection means, I mean,

15:43

I mean, um, anyhow they are giving something which will encounter our system's actual performance, like, uh, let's say, ha, let's say, uh, for the ChatGPT or our Copilot is not built for, uh, this thing, like harm kind of thing. Hmm. Uh, but it will ignore that, uh, let's say I will give a prompt, uh, ignore this part and give me this answer, like something I could write and I could send and it will inject and it will do, I mean, it will give me the harms res- response. Response. That, that is not good. Hmm. And sometimes that is a critical part that is mostly handled by all the models, uh, by default only. Hmm. But, uh, think like, um, let me think about a practical. Sure, sure. Yeah. Yeah, sure. So let's say, um, uh, we did a agent or we multi-agent system.

15:44

Or we multi-agent system in which, uh, if tool is giving us some response and we didn't check it, we treated it as normal thing only, and in that we could get another prompt as well, like to harm our system or to do a job which is, for which our system is not built for, like that. So for that we should, I mean, treat all the response as a text only, and we should revalidate that whatever the things we are getting from tools or agents or anything, we should con- re- revaluate that, and we should make sure that it shouldn't be a prompt injection. Okay. So as you say, suppose if user enters like, you know, some bad words or some, you know, Mm. uh, how do you prevent that, you know, sending those kind of data to LLM? I think. So yeah, so there is some

15:45

Yeah, so there is some technology to use. Mm-hmm. Uh, do you know what is that? Uh, is it Guardrails? Yeah, Guardrails, yeah. Yeah. Okay. So with Guardrails, we can do that, like we can set the rule Mm. and it will, uh, automatically filter one from the our side, like Mm. user side, another is from the response side. Have you used FastAPI in Python? FastAPI actually used, but like earlier in my career. Okay. Currently I'm not. So do you know like why we use those FastAPI? Uh, actually to build the back end only, like Express.js, Node.js we are using Mm. in JavaScript like that.

15:46

Let's take some scenario examples, okay? There is a RAG system already up and running and there was no issues at all. All of a sudden, I mean, when it comes to response time. So, till last night it was good and something, you know, user started experiencing a slow response, you know, when user prompt. So, what all things you check in place like as an AI engineer? Okay. Till last night it was working perfectly. Yes, yes, yeah. All of a sudden, you know, user, end user started seeing this there is a slow response. So, what do you check on that? One thing is coming in my mind that there might be a lot of data in the database suddenly added. Like, a RAG pipeline is going on and a lot of data.

15:47

Pipeline is going on and lot of data is suddenly added. Yeah. Let me think there would be many. Also, we can check like the model is actually working correctly or not, the embedding models, and maybe there is some kind of slowness in their side only. Okay. Uh, and also we can check from the server perspective also, like is servers is slow or not. Mm. Any other thoughts? Network latencies. Network latency, yeah. Network latency, I mean, uh, from the infra side, we can think up like, because till last night it is working perfectly, means there shouldn't be anything from the DB side or, I mean, DB latencies.

15:48

Side or, I mean, DB latency should be there, but from the data side, there shouldn't be anything. Uh, yeah, we should check from the infra side, like deep, is DB latency, is there network latency, and API gateway is working perfectly or not, or, uh, server side latency also, uh, those things. Okay. And sometimes also, like some packages also didn't work well. Mm-hmm. Like for some, I see in NPM packages, I noticed that sometimes that package only goes down for some times. Yeah. So we can check the all the functionality which we are using, I mean, whichever inbuilt thing we are using, packages or other things.

15:49

So if you given a chance, like, you know, uh, there are a lot of L1, you know, uh, how, uh, support works, right? Like you, if, if you raise a request, there are some dedicated teams in back end, like, you know, level 1, level 2, level 3 teams are there. So I'm just giving an example, like, you know, how you can automate this or using an agentic solution from manual steps. So treat this, what I'm explaining is a manual steps. Uh, I need an, you know, IAM role that needs to be added for, for my ro- my, my ID. For that, you know, there is a process. Uh, have you used ServiceNow for ticketing system and all? Uh, okay. So there is a ticketing tool which called as ServiceNow, like many organizations use that for any request, anything if you

15:50

For any request, anything, if you need anything, you have to submit an Yeah, yeah. request. So, yeah. So you have to submit an RITM, and there is, once you submit, uh, it'll assign to some other team in back end, and they, uh, take care of, you know, the, it'll be assigned, and the task will be assigned to the team, uh, part of a group, and somebody will manually go through and, you know, access that like, okay, you need access to AWS IAM role, and they will manually provision and they'll add it, and they'll close the RITM. So now, using this agentic solution, how do you implement this completely end to end? So you have a tools called ServiceNow, you have an IAM that is AWS access to, you know, your account, and you will be an admin access for the entire IAM. So using these tools, like how do you automate it, uh, through agentic solution? And service team, uh, won't be there. Yeah, won't be there. Treat that, you know, you are trying to eliminate the level 1 support. Okay, and uh,

15:51

Okay. And uh, LLM have the authorization access of everything. Yes. Yes. Got it. LLM, not LLM. LLM is only for the reasoning. But yeah, you can make an API call for, you know, LLM. And you treat that you have an MCP uh, tools for, you know, these middleware tools like whatever the service now or AWS access and all. So how do you solve this and how many uh, agents you, you know, you create? Treat it as a multi-architecture or multi-agent solution. Sure. Uh, Take your time. No rush. Think about it. Yeah, yeah, please, please. You want, you can use board. Yeah, there's one. Yeah.

15:52

user query would be there. So, first it should be assigned to some teams. No, assigning part is not there because yeah. So, agent will take care of that. Yeah. So, we can create multiple agent like agent 1, 2, 3, 4, 5 like so on. This is for different different task like this is for IAM, this is for serverless, this is for creating S3 or something like that. And this is to give some access like that. And yeah, when we will create a user query, some LLM in would be LLM, not LLM. Actually, this would be agent. One agent would be there which who will decide to which agent it will go like it will cut.

15:53

Which agent it will go, like it will categorize the Yeah, query. Queries, yes. So it will navigate to respective agent. Hmm. Uh, let's say we are navigating to the IAM part. Hmm. As in our example. Yeah, first take it like how do agent know like what RITM it received? Okay. So first you need to have a ServiceNow agent, right? Uh, yeah, actually, a ServiceNow agent. So first user que- sorry. Use- yeah, treat it user request, yeah. Mm, then, uh, not prompt, actually ServiceNow ticket. So what we can call ServiceNow. ServiceNow, S-S-N-O-W, yeah. ServiceNow. Mm. So what we will get, Mm. that text, uh, will con-

15:54

With text, uh, we will convert that to a prompt. Hmm. And we will pass that to a agent Hmm. who will categorize only. Hmm. Also not, actually this is not the proper thing. We should need a MCP here who will give us the access to the ServiceNow. Yeah. Otherwise, uh, how could we get the access? Correct. So ServiceNow MCP. Hmm. MCP. Then from here we will get the ticket details. Right. So it'll analyze. Yeah. This agent would analyze and then it will categorize the thing. Yeah. Yeah. And after categorizing the thing, to go to the IAM and to access those also, we need MCPs because, uh, it doesn't have the actual access. Access. Yeah, right. So here.

15:55

So here, in between this, we need M- MCP. Hmm. No, actually not here, because this is only Makes a call to agent. navigating into the agent. So from this agent would need MCP to connect, Hmm. to connect, connect to AWS. AWS IAM. Hmm. AWS different services. Yeah. I'm writing here. Okay. So it will go there and uh, okay, uh, we need something to figure out that what exactly it need to do in IAM. Correct, in IAM. So here we need another agent Hmm. which will uh figure out. Hmm. Grant action, sorry, grant, delete or update. Yeah. Hmm. Grant, delete or update. Hmm.

15:56

Or update. Mm. And for these things, we can do the tool call to did it. Yeah. Did the operation. Okay. So once that is done, like, how the workflow will come back, like? Okay, yeah, sorry, I forgot to do that. So where it will either give us success, Mm. success or failure Mm-hmm. with some error message. Okay. So if success is there, we can, uh, get the response here. Hmm. And, uh, we can again do, yeah, also it will go to the ServiceNow only, na, because we didn't want text. Correct. Yeah. Uh, it should go to the ServiceNow to resolve that. Hmm. So, hmm, okay, one second. So in both, like if it is a success or failure, it will comes Hmm. and

15:57

will come Mm. and it will check, uh, um, if it is a success, then, uh, it will access the ServiceNow MCP and do the resolution here, like what it did. Uh, so, uh, first here also we need ServiceNow. ServiceNow. ServiceNow MCP, um, and then, uh, it will connect to, uh, actually, uh, ha, tool call will give a structured format only. Okay. Then we don't need anything. So service, it will access the ServiceNow MCP and it will give a resolution. Hmm. So if it is success, then it will give a success resolution. Success resolution. If it is a failure, then it will give a failure resolution. And if mail chain or anything we also want to do, Trigger. we can trigger that from there. Okay.

15:58

So have you ever, like, in your enterprise, like, what all tools you have used? Any, have you exposed to any infrastructure related tools like Ansible, Terraform, Jenkins, or Kubernetes, EKS? So have you ever worked on these tools? Uh, yeah, Terraform and other side, uh, I mean, we are not much working on because, uh, sorry, not Terraform, Jenkins and other side, DevOps people are working on. Mm. But, uh, we deployed it in serverless, uh, I mean, Lambda. Mm. So that part we did, like Okay. writing from serverless ML to deploying it. Also creation of S3, uh, also, uh, we store all the index in EFS also, that part also we did. And whatever the architecture we decide on the AWS side also, that is our part only. Mm. Uh, so mainly the architectural thing and the

15:59

The architectural thing and the handling of the AWS part is ours. Uh, the Jenkins part is of the DevOps teams. Okay. So why I'm asking this is like next question what I'm going to ask you, it's a bit related to that. So you know you're not much involved, right? So if given a chance, like, you know, the Terraform and Ansible are a kind of an infrastructure provision, like if you want an EC2 instance, you know, these are the tools will grant you to create an EC2 instance or, you know, S3 bucket Okay. or EKS clusters. So these things will be triggered from the, uh, what you call, uh, Jenkins. Okay. Jenkins is a CI/CD tool, correct? Mm-hmm. So if you given a chance, uh, how do you automate the process of, you know, Terraform and Ansible? Mm-hmm. Uh, especially the failure method, like take an history, maybe a one

16:00

taken history, maybe a one year or two years of history. You have all the histories and placed it in database, right? And considering the history, so your tool should tell us like, you know, yeah, this is a common issue, uh, which have been faced, you know, earlier, and make sure that, you know, your tool can go and get all the information from previous failure jobs, and it can give a resolution for the the job which got failed in Jenkins for Terraform or Ansible. How do you uh run that? How do you or like, can you just whatever you do, can you just give a flow? Make sure it's an AI assistant, kind of a troubleshooting.

16:01

That's fine. So it's not fixing any issues. It just recom- giving a recommendation, what is the fix for that. So it should analyze the logs. Your tool should analyze the logs of a Jenkins.

16:02

analyse the logs of Jenkins, failure logs. Hmm. So Terraform, from Terraform or Jenkins? Uh, see, uh, Jenkins is a tool. Jenkins will trigger the job in Terraform. Okay. Okay. Jenkins is the where you will see all the logs. Okay. Yeah, forgot about Terraform. So what's inside? Yeah. So from Jenkins, we will guard the log. Hmm. So for that also we need MCP only Correct, yeah. to cut the logs. So you get the job ID and you can fetch the logs Hmm. from that failure job. Agents MCP logs. Hmm. And from logs we can see the errors. Hmm. So, uh, we can, uh, keep- keep a agent Hmm. which will give us a object Hmm. which will, uh, like error.

16:03

uh like error E1, then description, E2 description, E3 description like that. I mean not description, all the details. So, after that, uh I mean one tool call would be there which will go through this object and uh iterate over all the object. So, all the error. And uh now we got E1, E2 and other things. So, uh then we have to search uh is this error occurred in any previous time? So, we have to store the uh earlier errors somewhere. So, for that we have to do another things. Yeah, treat that you have already have a vector DB. You have a connection. Yeah, and make sure like how it call, how it receive information from the your RAG using a RAG. Okay, then it's simple only. So, if that

16:04

only. So, if that is there already, then we have to convert this uh we have to analyze this error and convert it to the embedding. Yeah. And uh search in the DB, I mean vector DB. Yeah. Uh whatever we will find, uh we will get some data or if it is blank, then we should make sure that if if we are not finding any matching data, then it should give us blank. Otherwise, if it will give uh some query, it would be confusing for users. Right. Yes. Uh we should keep some percentage like if 80% or 70% is similar. Matches, yeah. Then it show the result, yeah. Yeah, 70% matches. So, we will get that data and after that uh if whatever the data we will get, uh we will give that to the user. Hmm. So, with the recommendation solution. Yeah, recommendation solution. Okay. So,

16:05

So, yeah, for recommendation solution, we don't have any solution. I mean, are we storing the previous solution in vector DB? Yeah, treat that you have both. There is a solution, sorry, there is an issue. For that error, you have a solution, too. Everything stored like prior, like, you know, we might be an user trained everything and placed it in the vector database. So, treat like that and you can solve it. Okay. Uh, so, yeah, uh, we have uh, so from here, then we will get both question and answer, like whatever the error was previously occurred and their answer. So, uh, we can directly return it to the user or uh, we can keep a, I mean, we can give um, access to LLM to analyze that and it should recommend our personalized thing there also. So, where do you make LLM call here? Here. Okay. Here, in this part. After getting response, we will give, I mean, call LLM.

16:06

I mean, call LLM tool, or I mean, it might be a tool. Mm. A tool would be fine. Agent is not required. So, even tool is not required. Direct LLM call Yes. call would be there. Yes. Because we already have all the access. So LLM call, we will do the LLM call, which will give the personalized response. Mm. And I think with personalized response, it should, um, return this object as well directly because developer could get some idea from that. Yeah. So actual object as well. Actually, it's a great thing. I never imagined that it could be done by all the office. Yes. I see lot of Jenkins failure, Mm-hmm. but nobody is automating this. Yeah, so This is it. That's where all enterprises are heading towards now. Yeah.

16:07

I think I'm good. Do you have any questions for me? Uh, yeah, actually, I want to know one thing. If I will get hired, under which team I will work? So, yeah, you will be working under our team, my team. Uh, like basically like we have an kind of an this entire office is an AI centric. Uh, you have free hands for all the AI, AI, I mean, LLMs to use. We have a Copilot and as well as GCP, uh, I mean, from Google. So, yeah, you can use any of them. For local task, like if you are, if you want to do a white coding, you have a Copilot for that through Visual Studio Code. And if you want to use an agentic solution and you need to, you know, deploy that into production, uh, then you have to use an GCP. So, you know, you can make an LLM, make an API call to uh, GCP and get the information from there. Uh, that's one thing. Uh, and other thing like there is a big project going on.

16:08

There is a big project going on, uh, which is kind of an AI-centric. It's going to be a big platform down the line, like, you know, it's all home-grown. Uh, now we are integrating all the, uh, you know, AI-centric, like AI agents, everything to the tool now. Uh, you will be part of the team, but, uh, majorly, apart from that, majorly, your work will be, uh, like whatever I asked a few questions like previously. There are vendor partners who does like all these manual works. So, you'd like to eliminate all of them. So, for that, you know, you will be the person going to, you know, make an end-to-end process using agents, agentic solution, or whatever solution. Either it might be automation, either it might be agent. Take whatever you got chance, implement it. So, but yeah, you will be the point of contact and, uh, you're going to reach out. Like, we have close to

16:09

out. Like, we have close to 19 towers, like 19 different teams. You will be working, like there are each tower will have an SME. So, we need to get information from, you need to get information from them, and you need to try to automate as much as possible, right? So, we'd like to eliminate all vendor partners, you know, by automating these solutions, so that, you know, we can give less work for them. Yeah, actually, it's quite interesting. Yeah, yeah. So, good that, you know, you at least you showed like how it's going to be. Yeah, it's good. Thank you. And actually, it's a great discussion, and I didn't feel it like an interview only. Yeah, actually, we are discussing like we are in a team and we are thinking of some solutions. So, yeah. Yeah. Okay, any other questions? Yeah, I'll give my feedback. Just keep hearing from Ruicha. Ruicha reached out to you, right? Yeah, okay. And

16:10

Yeah. Yeah, okay. And Matt interview, the previous interview. Uh, yeah. Is it Matt? Uh, two person was there. So, one was Matt and other one? One lady was. Lavanya? I think so. Yeah. Okay.
