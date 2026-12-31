# Simfolio Forecasting Research

How closely do probabilistic forecasts match the returns that followed? This open-source Python toolkit compares the distribution each model forecasts with the returns observed over the same dates. Bring your own return history and forecasting model, or supply simulated paths you have already generated.

The toolkit repeats the comparison at successive starting dates and reports which horizons your data support. It uses the standardized continuous ranked probability score (CRPS) described in [Adaptive Forecasting of Asset and Portfolio Returns](https://simfol.io/research/simfolio-forecasting-methodology-white-paper.pdf) (PDF, Simfolio sign-in required). Lower scores indicate a closer match. You can also compare models in pairs by resampling groups of starting quarters.

The [methodology page](https://simfol.io/methodology#frontier-model) summarizes the historical study of Frontier, Simfolio’s proprietary forecasting model. This repository contains the evaluation tools. The study’s data, fitted models, benchmarks and results are separate.

## Evaluate your forecasts

Run these commands from the source directory with Python 3.10 or newer. The toolkit uses only the standard library. Use the same planning options in both commands.

```sh
python -m forecasteval plan returns.csv --min-train 500 --show-requests
python -m forecasteval evaluate returns.csv --min-train 500 --members 100 --predictions mine=simulations.jsonl
```

The returns CSV needs `date,return` with increasing ISO dates and decimal daily simple returns. Use `--return-kind log` for log returns. The JSONL file needs one `series,origin,end,paths` record per planned request, in plan order. Each record contains the same number of equally weighted paths, each with one daily log return per held-out observation.

To run your own local Python model, pass `--model NAME=MODULE:FACTORY` in place of the JSONL file. Choose a comparator with `--reference NAME`. See `plan --help` and `evaluate --help` for input options and the plugin interface.

This toolkit is licensed under the [MIT License](LICENSE).
