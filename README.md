# StayPilot AI

StayPilot AI is a production-ready multi-agent hospitality platform that transforms hotel booking and guest service workflows into intelligent, natural conversations. Powered by coordinated AI agents, it enables guests to search rooms, understand policies, modify reservations, manage cancellations, and receive personalized assistance through a seamless conversational experience.

Built with advanced agent orchestration, StayPilot AI replicates a hotel's operational team by deploying specialized AI agents for booking, policy analysis, reservation management, and guest communication. The platform reduces support workload, eliminates friction in complex booking scenarios, and delivers 24/7 personalized guest experiences with memory-driven interactions.

## Architecture Overview

### Multi-Agent Orchestration
- **Supervisor Agent**: Orchestrates workflows with persistent memory and policy-aware routing
- **Specialized Agents**: Each handles a specific domain (search, booking, policies, notifications)
- **A2A Communication**: Agents collaborate through Agent-to-Agent protocols
- **Policy-Aware Workflows**: Automatic compliance checking before any booking action

### Amazon Bedrock AgentCore Integration
- **Memory Service**: Persistent conversation context across sessions (7-day retention)
- **Gateway Service**: Secure Lambda function access via Model Context Protocol (MCP)
- **Runtime Service**: Production deployment with automatic scaling and observability
- **Identity Service**: OAuth2 authentication with fine-grained access control

### AWS Infrastructure
- **Lambda Functions**: Business logic for hotel inventory, booking, and policy management
- **DynamoDB**: Hotel inventory and reservation data storage
- **Cognito**: Authentication and authorization for AgentCore Gateway
- **Knowledge Base**: Hotel policies and advisory information (Bedrock Knowledge Base)

## Technology Stack

**AI & Agents:**
- Amazon Bedrock AgentCore (Memory, Gateway, Runtime, Identity)
- AWS Strands Agents (Multi-agent framework)
- Model Context Protocol (MCP) for tool integration
- Agent2Agent Protocol (A2A) for multi-agent communication

**Infrastructure:**
- AWS CDK (TypeScript) for infrastructure as code
- AWS Lambda for business logic
- Amazon DynamoDB for data storage
- Amazon Cognito for authentication
- Amazon Bedrock Knowledge Base for policies

**Application:**
- Python 3.12 with async/await patterns
- Pydantic for configuration and data validation
- UV package manager for dependency management
