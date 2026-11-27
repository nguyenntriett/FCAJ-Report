---
title: "Event 3"
date: 2026-10-24
weight: 1
chapter: false
pre: " <b> 4.3. </b> "
---

# Summary Report: “First Cloud AI Journey”

### Event Details

- **Date and time:** Saturday, October 24, 2026, 9:00 a.m. – 12:00 p.m.
- **Location:** Bitexco Financial Tower, 26th Floor, Ho Chi Minh City, Vietnam
- **Role:** Attendee

### Speakers

- **Thinh Nguyen** – STYL Solutions
- **Nghi Danh Hoang Hieu** – AI Engineer at Renova Cloud
- **Kieu Nguyen Dang Khoa** – Technical Lead, Digital Transformation at ACB

### Event Objectives

The First Cloud AI Journey meetup explored how engineering teams are turning cloud and AI ideas into working systems. Across five short sessions, the event covered Vietnamese voice AI, security boundaries for AI agents and cloud infrastructure, agent memory, and the operational practices needed to use AI responsibly. It offered a practical perspective on designing useful AI experiences while keeping the systems around them secure and manageable.

### Key Highlights

- **A live Vietnamese Voice AI interview demonstration:** Thinh Nguyen presented an AI interview system and demonstrated it in a real phone call. The AI conducted an initial Vietnamese-language screening interview for a cloud engineer role, showing how speech recognition, interpretation, and spoken responses come together in a user-facing interaction.
- **Cross-account access in AWS Organizations:** One security session examined how to manage access across AWS accounts, emphasizing the importance of defining permissions and boundaries for cloud resources.
- **Security checks in the development workflow:** Another session discussed scanning Infrastructure-as-Code during pull requests and testing staging environments with an adversarial user persona to identify potential weaknesses before release.
- **Memory for production agents:** The AgentCore session introduced short-term and long-term memory and raised the design questions involved in giving agents access to context over time.
- **Operational safeguards for agents:** The closing discussion covered tracking token use by component, removing stale context, and preventing agents from taking destructive actions.

### What Was Learned

- **Latency is part of the user experience:** A voice assistant needs to listen, interpret, respond, and sound natural within a conversation. Accuracy alone is not enough if delays make the interaction feel broken.
- **Autonomy needs clear boundaries:** Before connecting an AI tool to real systems, teams should decide what it can access and which actions it is allowed to perform.
- **Security belongs in the development lifecycle:** Reviewing Infrastructure-as-Code in pull requests and testing staging systems with adversarial scenarios can help surface risks earlier.
- **Agent memory requires active management:** Short-term and long-term memory can make agents more useful, but context should be relevant, current, and handled with care.
- **Operational controls matter:** Monitoring token consumption, removing outdated context, and restricting destructive actions help make AI systems more predictable and manageable.

### Applying to Work

- **Consider the complete interaction:** When evaluating AI features for SecureLearn, assess response time and the full user experience alongside the model's accuracy.
- **Set permissions before integrating AI:** Define what an AI component may read or change, and apply the principle of least privilege when connecting it to cloud resources.
- **Shift security checks earlier:** Explore adding Infrastructure-as-Code review and adversarial testing to the development and staging workflow.
- **Treat context as a managed resource:** If using agent memory, decide what information should be retained, when it should expire, and how to prevent stale or sensitive data from influencing later responses.
- **Monitor usage and actions:** Track AI-related costs and establish safeguards that require appropriate review before any high-impact or destructive operation.

### Event Experience

Attending **“First Cloud AI Journey”** helped me connect AI capability with the engineering work required to make it useful in practice. The Vietnamese Voice AI demonstration was especially memorable: Thinh Nguyen and his team showed the system conducting an initial interview by phone, turning an idea about conversational AI into an experience I could see and hear.

The security and AgentCore discussions complemented the demonstration by focusing on what needs to surround an AI feature in a real system. They encouraged me to think beyond what an agent can do and ask what it should be allowed to do, what context it should retain, and how its use should be monitored. Together, the sessions presented AI development as a combination of user experience, infrastructure, security, and ongoing operations.

### Key Takeaways

- For voice AI, responsiveness and conversational flow are important parts of perceived quality.
- AI agents should operate within explicit access and action boundaries.
- Security checks are more useful when integrated into development and staging workflows.
- Agent memory, token use, and potentially destructive actions need deliberate operational controls.
- Moving from an AI demonstration to a dependable system requires attention to the whole experience and its supporting infrastructure.

### Event image
![event image](/static/images/events/IMG_6240.jpeg)