# Just Peachy — Pioneer Evidence (2024)

## Overview

Just Peachy was a creator-focused AI/Web3 project associated with **Talisha White, Drew Raines, and Jeremy Meyers**. The surviving public artifacts document a prompt-driven workflow connecting LLM generation, specialized tools, decentralized storage, NFT minting, and blockchain deployment.

This page records evidence from the public repository and demo. It does not claim that Just Peachy was the first MCP server globally; formal MCP was publicly released by Anthropic in November 2024. The evidence supports an early **pre-Devin, pre-MCP tool-connected agent architecture**.

## Timeline

- **February 27, 2024:** The repository's initial commit was created.
- **February 23–March 2, 2024:** ETHDenver 2024 BUIDLathon build window.
- **March 1–2, 2024:** Drew and Jeremy commits added minting, NFT gallery, IPFS uploads, smart-contract updates, pixel-art generation, and DALL·E integration.
- **March 2, 2024, 11:51 PM:** Drew's Loom demo, “Building the Future of Work,” was recorded.
- **March 12, 2024:** Cognition publicly announced Devin.
- **November 25, 2024:** Anthropic publicly released the Model Context Protocol (MCP).

## Architecture documented in the repository

`futurehelp/my-minting-app` contains:

- DALL·E API integration in `src/services/generateDalleImage.js`
- Procedural pixel-art generation using Perlin/simplex noise
- S3 asset handling in `sendAiToS3.js`
- IPFS/Pinata file and JSON metadata pinning
- React minting workflow through `MintModal` and `useMint`
- ERC-721 minting in `contracts/BasicMintingContract.sol`
- Marketplace, swap, staking, and vault contracts
- Hardhat configuration for Base Sepolia and Arbitrum Sepolia
- Deployment records and testnet contract addresses
- Application attribution: “Built with JustPeachy.ai”

## Evidence links

- [Public repository](https://github.com/futurehelp/my-minting-app)
- [“Building the Future of Work” Loom demo](https://www.loom.com/share/726d8ae097bf4a7993cf469aecb66045)
- [ETHDenver 2024 event record](https://ethdenver2024.devfolio.co/overview)
- [Cognition: Introducing Devin](https://cognition.com/blog/introducing-devin)
- [Anthropic: Introducing MCP](https://www.anthropic.com/news/model-context-protocol)

## Contributors

- **Talisha White** — credited project contributor.
- **Drew Raines** — Loom owner and repository contributor (Git identity: `drew <sxswfuture@gmail.com>`).
- **Jeremy Meyers** — credited project contributor; repository commits use the identity Jeremy Meyer (`jeremypatrickmeyer@gmail.com`).

## Evidence standard

The repository and Loom directly establish a working 2024 implementation and demo. The architecture is best described as an early, tool-connected, worker-based agent system that anticipated later MCP-style integrations. Claims about a 2023 origin, formal MCP-server implementation, or global first priority require additional dated source code, submission records, transaction receipts, or independent coverage.