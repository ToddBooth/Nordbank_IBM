# Nordbank on IBM Cloud · AI-assisted banking and Linux operations

[Original three-cloud comparison](https://claude.ai/artifact/Bk1UCL71pagjhMzh1FpBCm) · [IBM design](https://toddbooth.com/nordbank-ibm/)

I connected a Python function on IBM Cloud Code Engine in Frankfurt to **Granite 4 H Small through IBM watsonx.ai**. In the live log example, the service reduced **1,570 synthetic lines to six AI findings** and quarantined one pattern before inference.

## Try the demo

Choose **Open live demo** in the IBM design. Use fictional examples only. Cold starts and model responses can take several seconds.

1. In **Policy assistant**, ask “How fast is a replacement card delivered?” Check the group policy citation `POL-CARD-01#2`.
2. In **Log triage**, ask “What changed in the logs today?” Compare the generated explanations with **Rules & excerpts**, which makes no model calls.

## What I tested

On 31 December 2026, all eight rules workflows returned HTTP 200 on the deployed function. Live AI checks verified the policy citation and six log findings. I also checked that the public function rejects private routes, live fleet requests and requests from an unrelated browser origin.

A draft containing an unsupported number was withheld. A health assessment that did not match the evidence fell back to rules. When the draft service timed out, I added a separate fallback that discards the incomplete response and shows a labeled policy excerpt without a second paid attempt. The model can search policy but cannot read account history or execute changes.

## How I tested recovery

I replayed the same 1,570 lines locally against the IBM, Oracle, AWS, Azure and Google Cloud implementations. Each made one simulated generation attempt. After a timeout or output limit, all five agreed on the six findings, the quarantined pattern and the three proposals awaiting approval. This comparison checks application behavior under failure. The deployed Granite checks above cover model responses separately.

## Cloud services and vendors

**Six services across two vendors.** Five IBM services support the demo. Microsoft hosts the portfolio and design.

1. **IBM Cloud Code Engine** builds and runs the function and holds its backend credential in a managed secret.
2. **IBM Cloud Container Registry** stores the private code bundle.
3. **IBM Cloud IAM** authenticates the dedicated service identity.
4. **IBM watsonx.ai Runtime** runs Granite for answers, triage, drafting and incident reports.
5. **IBM Cloud Object Storage** uses conditional writes to reserve each model attempt across workers.
6. **Microsoft Azure Static Web Apps** hosts the design and portfolio. Demo requests go directly to IBM.

Visitors share 30 model attempts per UTC day. A question may require multiple calls, and incomplete attempts count. The IBM Lite plan also has its own usage limits. Rules mode remains available when the model allowance runs out.

