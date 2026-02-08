# Standing Desk Sitting Duration Monitor

## Overview

The Standing Desk Sitting Duration Monitor is a blockchain-based ergonomic tracking system designed to monitor and analyze standing desk usage patterns. This project addresses the common problem of expensive standing desks being underutilized and stuck at sitting height, effectively becoming expensive regular desks.

## Problem Statement

Many people invest in ergonomic standing desks with the intention of improving their health and posture. However, these desks often remain in the sitting position for extended periods, rendering the health benefits and financial investment meaningless. This smart contract system provides transparency and accountability for desk usage patterns.

## System Architecture

The system consists of two primary smart contracts:

### 1. Motor Adjustment Frequency Tracker
This contract monitors and records how frequently the standing desk's height adjustment mechanism is activated. It provides insights into:
- Total number of height adjustments
- Time between adjustments
- Usage patterns over time
- User engagement with the desk's core functionality

### 2. Health Investment Utilization Score
This contract calculates the return on investment (ROI) for the standing desk by:
- Tracking total minutes spent in standing position
- Calculating cost per minute of standing
- Providing a utilization score based on desk price vs. actual usage
- Generating health impact metrics

## Features

- **Immutable Usage Records**: All desk adjustments are recorded on the blockchain
- **ROI Calculation**: Automatic calculation of desk investment value
- **Usage Analytics**: Comprehensive tracking of sitting vs. standing time
- **Transparency**: Publicly verifiable usage data
- **Accountability**: Clear metrics for ergonomic habits

## Technical Stack

- **Language**: Clarity (Stacks Blockchain)
- **Development Tool**: Clarinet
- **Smart Contracts**: 2 primary contracts
- **Blockchain**: Stacks (Bitcoin-anchored)

## Use Cases

1. **Personal Health Tracking**: Individuals can monitor their own desk usage habits
2. **Corporate Wellness Programs**: Companies can track ROI on ergonomic equipment investments
3. **Insurance Integration**: Usage data for health insurance premium calculations
4. **Desk Rental Services**: Verify usage patterns for shared workspace equipment
5. **Product Design Feedback**: Desk manufacturers can analyze real-world usage patterns

## Getting Started

### Prerequisites

- Clarinet CLI installed
- Node.js and npm
- Git

### Installation

```bash
# Clone the repository
git clone <repository-url>

# Navigate to project directory
cd Standing-Desk-Sitting-Duration-Monitor

# Install dependencies
npm install

# Check contract syntax
clarinet check

# Run tests
clarinet test
```

## Contract Interaction

### Motor Adjustment Frequency Tracker

Track when the desk motor is activated:
```clarity
(contract-call? .motor-adjustment-frequency-tracker record-adjustment)
```

Query total adjustments:
```clarity
(contract-call? .motor-adjustment-frequency-tracker get-total-adjustments)
```

### Health Investment Utilization Score

Record standing time and calculate ROI:
```clarity
(contract-call? .health-investment-utilization-score record-standing-time u60)
```

Get utilization score:
```clarity
(contract-call? .health-investment-utilization-score get-utilization-score)
```

## Smart Contract Design

Both contracts follow these principles:
- **Simplicity**: Clean, readable code without unnecessary complexity
- **Security**: Input validation and error handling
- **Efficiency**: Optimized for minimal transaction costs
- **Modularity**: Self-contained contracts without cross-contract dependencies

## Data Privacy

While usage data is recorded on-chain, the system is designed to:
- Not collect personally identifiable information
- Allow users to control their data visibility
- Provide optional anonymization features

## Future Enhancements

- Integration with IoT desk sensors
- Mobile app for real-time monitoring
- Gamification features for healthy habits
- Social features for desk usage challenges
- Advanced analytics and reporting dashboard

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

## License

This project is open source and available under the MIT License.

## Acknowledgments

This project was created to bring transparency and accountability to ergonomic equipment usage, helping individuals make the most of their health investments.

## Support

For questions, issues, or feedback, please open an issue on the GitHub repository.

---

**Remember**: The best standing desk is the one you actually use. Let's make sure we're getting our money's worth! 🚀
