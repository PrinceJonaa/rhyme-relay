# Rhyme Relay

**Train your ear. Find your next sound. Keep the cypher moving.**

Rhyme Relay is a real-time freestyle training playground for artists. Instead of writing lyrics for the artist, it exposes rhyme families, stressed-vowel combinations and possible transitions while the artist improvises.

## Start a session

Open [index.html](index.html) locally in a browser (download it from GitHub first), or clone:

```sh
git clone https://github.com/PrinceJonaa/rhyme-relay.git
cd rhyme-relay
python3 -m http.server 8000
```

Visit http://localhost:8000. No account, package installation, API keys or build step required. The current prototype uses a curated vocabulary. It is not a complete English rhyme dictionary and has no microphone input yet.

1. Play an instrumental separately and enter its BPM.
2. Choose Word Bank, Sound Relay, Multis or Cypher.
3. Select a sound and bars per prompt. Start, pause or advance manually.
4. In Cypher mode, alternate between two artists.

## Development

- [Roadmap](ROADMAP.md) | [Issues](https://github.com/PrinceJonaa/rhyme-relay/issues) | [Discussions](https://github.com/PrinceJonaa/rhyme-relay/discussions)
- [Architecture](docs/architecture.md) | [Training model](docs/training.md) | [Phonetic engine specification](docs/phonetics.md)
- [Session guide](docs/session-guide.md) | [Privacy](docs/privacy.md) | [Contributing](CONTRIBUTING.md)

Current source: a standalone HTML/CSS/JavaScript prototype. The revised modular architecture is the approved target, not yet implemented. Start with #17, #23, #18, #2 and #1; phonetic indexing #4–#5 can proceed alongside transport work.

- [Audio reuse research ledger](docs/research/audio-reuse.md) | [Beat-slot pacing](docs/beat-slot-pacing.md) | [Cadence Trainer](docs/cadence-trainer.md) | [Decision log](docs/decisions.md)

Planned upgrades include imported instrumentals, tap tempo, metronome, looping, beat-aware prompts, and a dedicated variable-density accent-anchored cadence drill.

## Cost policy

No automatic GitHub Actions workflows. Use local/manual smoke checks and only add CI with explicit maintainer approval. No paid dependencies or external APIs by default.

## License

No project license has been selected. Do not assume public visibility grants permission to redistribute or modify outside applicable GitHub terms. Third-party data must retain its own required notices.
