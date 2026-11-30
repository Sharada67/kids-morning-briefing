# kids-morning-briefing
An n8n family assistant that builds a prioritized morning briefing and searches sample emails in chat

# Kids’ Morning Briefing and Chat

This n8n workflow turns fictional school, clinic, and activity emails
into a prioritized daily briefing and a searchable chat.

## Run the sample

1. Download `family-assistant-sample.json` and import it into n8n.
2. Click **Execute workflow** and open **Format result** to see the `digest`.
3. Open chat and ask “Where do I submit the field trip permission slip?”

The sample runs with the OpenAI node deactivated and shows matching
message excerpts. Model-generated answers are optional and require
an OpenAI API credential with available quota.
