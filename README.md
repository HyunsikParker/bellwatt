# Bellwatt

How much electricity did the school use after closing? Find the range a meter can actually support, then choose the most useful time to read it again.

## The problem

In Bellwatt’s example, a school closes at 4 p.m. Its meter goes up by 90 kWh between 2 and 8 p.m. Prorating by time puts 60 kWh after closing, but that assumes the building drew power at a steady rate. The readings alone don’t say that.

## Try it

Open the HTML file in a browser. Switch between **Minimum** and **Maximum**: one possible day uses 30 kWh after closing, another uses 90. Both match all three readings and stay below or at the school’s assumed 30 kW limit. The table shows where the energy goes in each case.

A caretaker who can visit at 3, 4:30 or 6 p.m. should choose 4:30 in this example. Even before seeing the meter, they know the range will narrow from 60 kWh to at most 15. Add 4 p.m. to the available times and the range collapses to one value: both ends of the after-hours window now have readings.

## How it works

The worksheet uses plain JavaScript and an HTML canvas. In each gap between readings, total energy is fixed. For the lower bound, put as much of that energy as the power limit allows outside the window. For the upper bound, put as much as possible inside. Add the results across gaps. To compare visit times, Bellwatt splits a gap at each proposed time and checks how wide the range can still be across every feasible new meter reading.

The results were checked against independent linear programs on 75 test cases. This is about deciding what to measure, not diagnosing waste. The readings must come from a cumulative import meter on the same day, and the power cap must be a defensible upper limit for the whole building. The school figures are fictional. No data leaves the browser.

## Acknowledgments

OpenAI Codex assisted with implementation, testing and writing. SciPy was used to check the calculations, and Playwright to test the interface and record the demo. Qwen3-TTS generated the narration with its Aiden voice. The worksheet itself has no external dependencies.
