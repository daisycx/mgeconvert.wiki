def tracedmodule_to_onnx(
    traced_module,
    output="out.onnx",
    *,
    graph_name="graph",
    opset=8,
    outspec=None,
    input_data_type: str = None,
    input_scales: Union[float, List[float]] = None,
    input_zero_points: Union[int, List[int]] = None,
    require_quantize=False,
    param_fake_quant=False,
    quantize_file_path="quant_params.json",
):
    pass