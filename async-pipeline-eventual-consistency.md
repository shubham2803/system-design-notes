# How I Redesigned a Synchronous Pipeline into an Asynchronous, Eventually Consistent System

*(Or: How I Stopped Blocking and Learned to Love Events)*

## Background

Our original data pipeline was built as a strictly synchronous flow. Each step waited patiently (and sometimes not so patiently) for the previous one to finish. Requests marched through the system in a neat, linear fashion—like a conga line where one tired dancer could ruin everyone's night.

At first, this was easy to understand and even easier to break.

As traffic grew, latency stacked up, failures cascaded, and scaling became an all-or-nothing affair. Most impressively, the system insisted on strong consistency everywhere—even when nobody asked for it.

This write-up explains how I redesigned that pipeline into an asynchronous, eventually consistent system, why it was necessary, and what it taught me about building systems that don't panic under pressure.

## Original Synchronous Architecture

### Flow Characteristics

- Request enters Service A
- Service A blocks on Service B
- Service B blocks on Service C
- Everyone blocks on that one dependency that's "usually fast"

### Example (Before)

```
function handleRequest(request):
    resultA = serviceA.process(request)
    resultB = serviceB.process(resultA)
    resultC = serviceC.process(resultB)

    return resultC
```

This code works great—as long as nothing fails, nothing slows down, and nobody deploys on Friday.

### Problems Observed

- Latency = "just one more call" × N
- A single timeout ruined everyone's day
- Retries multiplied like rabbits
- Partial progress was… emotionally difficult to recover from

## Rethinking the Consistency Model

The turning point came when I asked a dangerous question:

**"Do we really need everything to be correct right now?"**

(Answer: no. The business wanted results, not philosophical purity.)

What users actually needed was:

- Confirmation their request was accepted
- Confidence it would be processed eventually
- Some way to tell if things went sideways

This meant we could stop pretending we lived in a perfectly consistent universe and instead embrace eventual consistency, like responsible adults.

## New Asynchronous Architecture

### High-Level Design

- Services stopped calling each other directly
- Events became the lingua franca
- Queues absorbed traffic spikes and emotional outbursts
- Each service handled its own state and minding its own business

### Architectural Shift

| Before | After |
|--------|-------|
| Blocking calls | Events |
| Shared fate | Loose coupling |
| "All or nothing" | Incremental progress |
| Panic on failure | Retry calmly |

## Event-Driven Pipeline (Pseudo-code)

### Event Producer

```
function handleRequest(request):
    event = {
        id: generateUUID(),
        type: "REQUEST_ACCEPTED",
        payload: request,
        timestamp: now()
    }

    eventBus.publish(event)

    return { status: "accepted", requestId: event.id }
```

We return early, confidently, and without waiting to see how the rest of the system feels about it.

### Event Consumer (Service A)

```
function onEvent(event):
    if hasProcessed(event.id):
        return  // because duplicates happen and that's okay

    try:
        result = processBusinessLogic(event.payload)
        saveState(result)

        emitEvent("SERVICE_A_COMPLETED", {
            correlationId: event.id,
            result: result
        })
    catch error:
        retryOrDeadLetter(event, error)
```

Idempotency here is not optional—it's survival.

### Downstream Consumer (Service B)

```
function onServiceACompleted(event):
    validate(event)

    updateLocalState(event.result)

    emitEvent("SERVICE_B_COMPLETED", {
        correlationId: event.correlationId
    })
```

No blocking. No waiting. Just progress.

## State Ownership and Idempotency

Eventual consistency only works if everyone behaves responsibly.

To make that happen:

- Each service owns its data (no "just this one join")
- Events are immutable (history is written in ink)
- Consumers track processed event IDs
- Replays are expected, not feared

```
function hasProcessed(eventId):
    return database.exists("processed_events", eventId)
```

This allows the system to crash, restart, replay, and still act like nothing happened—goals, honestly.

## Failure Handling & Recovery

Failures aren't rare edge cases anymore. They're part of the design.

### Retry Strategy

```
function retryOrDeadLetter(event, error):
    if event.retryCount < MAX_RETRIES:
        scheduleRetry(event)
    else:
        deadLetterQueue.publish(event, error)
```

If something really won't work, we stop trying and write it a strongly worded message in the dead-letter queue.

### Compensation Instead of Rollback

```
function compensate(transactionId):
    emitEvent("ROLLBACK_REQUESTED", {
        transactionId: transactionId
    })
```

Instead of distributed transactions (aka pain), the system moves forward toward correctness.

## Observability (Because Vibes Are Not Enough)

Async systems are only manageable if you can see what they're doing.

This required:

- Correlation IDs everywhere
- Structured logs
- Metrics for queue depth, lag, retries
- Tracing to reconstruct what actually happened

Without this, debugging becomes interpretive dance.

## Trade-offs and Challenges

### What Got Harder

- Debugging across time and services
- Explaining temporary inconsistency to humans
- Writing tests that don't assume linear reality

### What Got Easier

- Scaling
- Handling spikes
- Surviving partial outages
- Sleeping during incidents

The system stopped failing loudly and started failing politely.

## Lessons Learned

- Strong consistency is expensive—use it sparingly
- Idempotency is not a "nice to have"
- Failure is inevitable; panic is optional
- Observability is architecture, not tooling

## Conclusion

Redesigning the pipeline from synchronous to asynchronous didn't just improve performance—it fundamentally changed how the system behaves under stress.

By embracing eventual consistency, we traded instant certainty for resilience, scalability, and sanity.

And in distributed systems, sanity is the rarest resource of all.
