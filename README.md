# From Competitive Programming to Cryptographic Systems: A Learning Journey

*You can review my production work and contributions at [my GitHub](https://github.com/Keyur279). Note: Some repositories remain private due to company policy.*

## Introduction

This document covers my learning journey from competitive programming to implementing cryptographic systems in hardware wallets. Over the past year, I went from algorithmic problem-solving to working on real cryptographic challenges. What started as an internship at [Cypherock](https://www.cypherock.com) (a leading crypto hardware wallet company) with little Web3 knowledge turned into leading implementations that would make us the 3rd company globally to support certain complex integrations.

## Part 1: Building the Foundation - Competitive Programming 

### Mastering Algorithmic Thinking

My technical journey began with competitive programming, where I achieved:
- **CodeChef Rating**: 1940 (4 Star - Top 1% in India)
- **Codeforces Rating**: 1684 (Expert - Top 1% in India)

Competitive programming taught me to break down complex problems systematically, recognize patterns, and debug intricate logical flows. The mental framework of "understand the problem → identify the approach → implement efficiently → debug systematically" became my core methodology.

### Teaching Complex Concepts

From January to July 2025, I worked as a mentor at [TLE Eliminators](https://www.tle-eliminators.com/our-mentors), guiding students through competitive programming concepts. My responsibilities ranged from explaining basic array manipulations to debugging advanced topics like binary lifting, segment trees with lazy propagation, and complex graph algorithms.

Teaching reinforced a crucial skill: the ability to identify knowledge gaps quickly and explain complex concepts in digestible chunks. When students got stuck on problems, I learned to trace their thought process, identify exactly where their understanding broke down, and guide them to the solution without giving it away entirely.

This experience proved invaluable later when I had to learn entirely new domains with minimal guidance.

## Part 2: The Web3 Transition - Cypherock Internship Begins

### Starting Point: Complete Web3 Novice

When I joined Cypherock in May 2025, I had some basic understanding of Bitcoin and smart contracts, but transaction signing, UTXO models, or cryptographic key management were completely new to me.

My first task was an onboarding POC for Bitcoin transaction handling - creating unsigned transactions and cryptographic signing to understand the overall flow. I had to understand Bitcoin's transaction structure from the ground up, working through resources like [this detailed guide on building transactions by hand](https://klmoney.wordpress.com/bitcoin-dissecting-transactions-part-2-building-a-transaction-by-hand/) to understand every byte of how transactions work without relying on libraries that abstract away the details.

For POCs and prototyping, I decided to use Trezor's open-source cryptographic library written in C. Since our firmware implementations need similar crypto functions, and Trezor's crypto library is well-audited and stable, it made sense to build POCs with it consistently.

### Learning Methodology: Research + Reverse Engineering

With no internal expertise for new blockchain integrations, I developed a systematic approach:

1. **Documentation Deep Dive**: Start with official blockchain documentation
2. **Competitor Analysis**: Study how established players ([Ledger](https://www.ledger.com/), [Trezor](https://trezor.io/)) solved similar problems
3. **Academic Research**: When implementations got complex, trace back to research papers
4. **Iterative Implementation**: Build POC → Test → Refine → Scale to production

### The Cypherock Integration Pipeline

I quickly learned that every new blockchain integration at Cypherock follows a specific pipeline:

```
Research & POC → Firmware (C) → SDK (TypeScript) → CySync (Electron) → Server
```

Each coin integration is a **solo project**. From initial research to production deployment across all repositories, you own the entire thing. This level of autonomy as an intern was scary but incredibly educational.

## Part 3: First Major Challenge - Monero Research

### The Initial Assignment

After completing the Bitcoin task, my first major integration assignment was Monero. This was a big challenge to throw at someone who had just learned Bitcoin basics.

### Why Monero is Different

Monero is the most complex blockchain integration you can do for hardware wallets. Here's what makes it so hard:

- **Transaction Size**: Monero transactions are ~15x larger than typical crypto transactions
- **Hardware Constraints**: Our devices have only 98KB of RAM
- **Privacy Complexity**: Ring signatures, stealth addresses, and RingCT 
- **Industry Context**: Only [Ledger](https://www.ledger.com/) and [Trezor](https://trezor.io/) have successfully implemented Monero hardware wallet support. Trezor (backed by SatoshiLabs) had to put out bounties to solve this problem.

### My Research Process

When I had to implement something this complex, I had to be smart about learning:

**Primary Research Sources:**
- [Dusan Klinec's academic research](https://github.com/Anonymous5164/Monero_Resources/blob/main/Monero_wallet_Trezor_integration_draft_v0_4_1.pdf) on Trezor's Monero integration
- Ledger's implementation analysis
- Monero's official codebase (though even they have [confusing sections](https://github.com/monero-project/monero/blob/master/src/serialization/binary_archive.h#L46))

**Key Decision**: Instead of trying to reinvent cryptographic algorithms designed by teams of PhD researchers, I focused on understanding proven solutions and adapting them to our hardware constraints.

### The Subdivision Algorithm Challenge

The core problem: How do you sign a transaction that's 15x larger than your available RAM?

**Solution**: Implement a subdivision algorithm that processes the transaction in chunks while maintaining cryptographic integrity. This required:
- Understanding Monero's ring signature mathematics
- Implementing memory-efficient transaction parsing
- Ensuring that partial signing doesn't compromise security
- Coordinating between firmware and host application for multi-pass operations

This isn't just an engineering challenge - it's a research-level problem that sits at the intersection of cryptography, embedded systems programming, and blockchain protocol understanding. Hence, aggressively studying and adapting Trezor and Ledger's proven approaches after thorough understanding and verification becomes the most sensible strategy.

### Current Status and Learnings

I completed a working POC that implements ring signatures and the full cryptographic pipeline. I even implemented Cypherock's submodule in Monero's official codebase for the POC (using JSON communication instead of USB HID since it was just a proof of concept).

However, during research I discovered a major blocker: Monero can't be integrated into our CySync application the same way other coins can. This isn't just our limitation - no hardware wallet company has managed to do this in their native application. Even Dusan Klinec spent months trying to solve this integration challenge.

Given this constraint, we finalized that in the next quarter we'll extend Monero support through Monero's official GUI and CLI applications, following the same approach as Trezor and Ledger. This bypasses the native application challenges while still providing users with hardware wallet security for Monero transactions.

### Strategic Decision

After presenting my research findings to the team, we decided it made more business sense to focus on integrations that could be completed within the quarter and delivered through our native CySync application. While Monero has a viable path forward through the official CLI/GUI approach, other coins like Stellar could deliver immediate value to users through our existing infrastructure.

So I shifted to Stellar for the quarter, with Monero research continuing in the background.

## Part 4: Cross-Chain Integrations - Stellar and Beyond

### Stellar (XLM) - Switching to a Practical Integration

After the Monero research phase, Stellar became my first complete end-to-end integration. The contrast was striking - where Monero had fundamental architectural challenges, Stellar had well-documented APIs and established patterns.

**Learning Process:**
- Studied Stellar's documentation and SDK
- Analyzed Ledger's Stellar implementation approach
- Built TypeScript POC using Stellar's established libraries
- Implemented C-side signing logic for firmware
- Integrated across all four repositories

**Key Insight:** Stellar's well-documented APIs and established libraries made this integration more straightforward, but it taught me the full integration lifecycle.

### XRP Extensions - Building on Existing Work

For XRP, I extended existing native XRP payment support to include token transactions. This project taught me how to build incrementally on existing codebases while maintaining backward compatibility.

The challenge was understanding the delta between native XRP payments and token transfers, then implementing those differences across the entire stack without breaking existing functionality.

### Siacoin - The UTXO Challenge

Siacoin presented a different class of problems. Unlike Stellar's SDK-rich environment, Siacoin required manual transaction construction and low-level protocol understanding.

**The Learning Curve:**
- No established libraries meant building everything from scratch
- UTXO model required deep understanding of Bitcoin-style transaction construction
- Had to handle low-level byte manipulation for transaction construction

This integration is funded by a **$25,000 grant from Sia Network**, recognizing the technical complexity and value of hardware wallet support for their ecosystem. My firmware integration PR is already visible in our repositories and will be completed by end of September, with remaining components being finalized and completed soon as well.

## Part 5: Learning Philosophy - "Go Deep Only As Much As Required"

### Core Principles

Through these diverse projects, I've developed a learning philosophy that balances depth with pragmatism:

**1. Leverage Existing Solutions**
Don't reinvent technical wheels designed by teams of PhD researchers or a team of Sr developers. Instead, understand proven solutions well enough to adapt them to new constraints.

**2. Systematic Reverse Engineering**
When documentation is insufficient, study how successful implementations work. This isn't copying - it's understanding design decisions and trade-offs made by experts.

**3. Research-First Approach**
For complex problems, start with academic papers and research. Understanding the theoretical foundation makes implementation decisions clearer.

**4. Cross-Stack Thinking**
Always consider how changes propagate through the entire system. A firmware optimization might create SDK complexity, or a CySync feature might require server changes.

## Conclusion
Tech Stack Adaptability
In this AI-driven era, picking up new tech stacks has become much faster than ever. The real skill isn't memorizing syntax or frameworks - it's identifying the problem statement correctly, designing a proper solution, and fixing edge cases through several iterations while referring to already available work.
My technical stack evolved from competitive programming (C++) to web technologies (TypeScript, Electron) to embedded systems (C firmware) to cryptographic libraries. But the core approach remained the same: understand the problem, find proven solutions, adapt them to constraints, and iterate until it works reliably.
What Actually Matters
Through these projects, I learned that the most valuable skills are:

Problem decomposition: Breaking complex challenges into manageable pieces
Research methodology: Finding and understanding relevant existing work
Systematic debugging: When things don't work, methodically figuring out why
Cross-system thinking: Understanding how changes in one part affect the whole

The specific technologies change, but these fundamentals transfer across any domain.
