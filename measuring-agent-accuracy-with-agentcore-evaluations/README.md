# Measuring Agent Accuracy with AgentCore Evaluations
In this practice solution, a customer support agent runs on Amazon Bedrock AgentCore and answers billing and account questions that read as fluent and confident. Amazon Bedrock AgentCore Evaluations scores those answers two ways: a reference-free evaluator rates them as helpful, while a ground-truth evaluator that compares each answer to a known-correct answer reveals the confident wrong ones. Correcting the agent's system prompt and adding a custom evaluator then turn that finding into a repeatable way to measure accuracy before a wider rollout.

Amazon Bedrock AgentCore is a managed platform for deploying and operating AI agents at scale, without managing the underlying infrastructure. Evaluation is a first-class part of the platform, not a separate tool, so the same console shows the agent and the scores the agent earns.

Amazon Bedrock AgentCore Runtime hosts the agent and runs each session in its own isolated environment. Every invocation emits a trace, which is what makes an agent measurable after deployment rather than only at build time.

Amazon Bedrock AgentCore Evaluations scores the quality of your agent by using a large language model (LLM) as a judge. The scores come from built-in or custom evaluators. Online evaluation continuously scores live sessions. On-demand evaluation scores specific traces that you choose.

A custom evaluator is a large language model (LLM) acting as a judge. Instructions define what quality means, and a rating scale converts that judgment into a number a team can track.

This environment inherits an evaluator named response_quality from an earlier engagement.

