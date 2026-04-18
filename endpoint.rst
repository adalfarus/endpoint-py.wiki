
endpoint package
****************


Subpackages
===========


Submodules
==========


endpoint.endpoints module
=========================

**class endpoint.endpoints.ArgparseEndpoint(*, prog: str = 'endpoint',
description: str | None = None, add_help: bool = False)**

    Bases: `EndpointProtocol <#endpoint.endpoints.EndpointProtocol>`_

    Adapter implementing `EndpointProtocol
    <#endpoint.endpoints.EndpointProtocol>`_ on top of argparse.

    The wrapper keeps a stable endpoint API while delegating parsing
    behavior to ``argparse.ArgumentParser``.

    **__init__(*, prog: str = 'endpoint', description: str | None =
    None, add_help: bool = False) -> None**

        Create an argparse-backed endpoint.

        :Parameters:
            *   **prog** – Program name used by argparse help output.

            *   **description** – Optional argparse description text.

            *   **add_help** – Whether argparse should auto-add
                ``-h/--help``.

    **add_argument(*args, **kwargs) -> None**

        Delegate argument registration to underlying argparse parser.

    **call(args: tuple[Any], kwargs: dict[str, Any]) -> None**

        Execute the configured callback with parsed values.

        :Parameters:
            *   **args** – Positional values passed to callback.

            *   **kwargs** – Keyword values passed to callback.

    **clear_implicit_argument_defaults() -> None**

        Remove all stored implicit defaults.

    **generate_help(prog: str = 'endpoint', automatic_help_args:
    tuple[str, ...] = ('-?', '-h', '--?', '--help')) -> str**

        Generate help output for the wrapped argparse parser.

        :Parameters:
            *   **prog** – Program name override for formatter
                compatibility.

            *   **automatic_help_args** – Unused compatibility
                parameter.

        :Returns:
            Generated help text.

    **get_argparse() -> ArgumentParser**

        Expose the underlying argparse parser instance.

        :Returns:
            Wrapped ``ArgumentParser``.

    **get_function() -> None | Callable**

        Returns the function the endpoint will be calling. Can return
        None if no function was set.

    **get_help_str() -> str**

        Return custom prepended help text.

        :Returns:
            Endpoint help prefix.

    **parse(arguments: list[str] | None = None, *, skip_first_arg:
    bool = True, automatic_help_args: tuple[str, ...] = ('-?', '-h',
    '--?', '--help')) -> tuple[list[Any], dict[str, Any]]**

        Parse argv with argparse and invoke callback when configured.

        :Parameters:
            *   **arguments** – Explicit argv list; defaults to
                ``sys.argv``.

            *   **skip_first_arg** – Skip program path token.

            *   **automatic_help_args** – Tokens that trigger
                help-return shortcut.

        :Returns:
            Tuple of positional values (always empty) and parsed
            kwargs.

    **set_argparse(parser: ArgumentParser) -> None**

        Replace the wrapped argparse parser.

        :Parameters:
            **parser** – Parser instance to wrap.

    **set_calling_func(func: Callable | None) -> None**

        Set the callback executed after parsing.

        :Parameters:
            **func** – Callable receiving parsed args and kwargs.

    **set_help_str(help_str: str) -> None**

        Set custom prepended help text.

        :Parameters:
            **help_str** – Text prepended before argparse help output.

    **set_implicit_argument_default(arg_name: str, default: Any) ->
    None**

        Store fallback default for mixed positional/keyword argument
        cases.

        :Parameters:
            *   **arg_name** – Argument destination name.

            *   **default** – Value used when argparse suppresses the
                destination.

    **set_implicit_argument_type(arg_name: str, default: Any) ->
    None**

        Store type for mixed positional/keyword argument cases.

        :Parameters:
            *   **arg_name** – Argument destination name.

            *   **default** – Type used when argparse “cannot” convert
                the type due to a bug.

**exception endpoint.endpoints.EndpointError(message: str)**

    Bases: ``Exception``

    Base error raised for endpoint configuration and runtime issues.

    **__init__(message: str) -> None**

        Initialize the endpoint error.

        :Parameters:
            **message** – Human-readable error message.

**class endpoint.endpoints.EndpointProtocol**

    Bases: ``object``

    Abstract interface implemented by endpoint parser backends.

    **abstractmethod add_argument(*args, **kwargs) -> None**

        Register one argument definition on the endpoint.

    **abstractmethod call(args: list[Any], kwargs: dict[str, Any]) ->
    None**

        Call the underlying endpoint function.

        :Parameters:
            *   **args** – Positional arguments for the endpoint
                function.

            *   **kwargs** – Keyword arguments for the endpoint
                function.

    **abstractmethod generate_help(prog: str = 'endpoint',
    automatic_help_args: tuple[str, ...] = ('-?', '-h', '--?',
    '--help')) -> str**

        Build endpoint help text.

        :Parameters:
            *   **prog** – Program name shown in usage output.

            *   **automatic_help_args** – Tokens recognized as help
                flags.

        :Returns:
            Formatted help text.

    **abstractmethod get_function() -> None | Callable**

        Returns the function the endpoint will be calling. Can return
        None if no function was set.

    **abstractmethod get_help_str() -> str**

        Return the endpoint-level descriptive help text.

    **abstractmethod parse(arguments: list[str] | None = None, *,
    skip_first_arg: bool = True, automatic_help_args: tuple[str, ...]
    = ('-?', '-h', '--?', '--help')) -> tuple[list[Any], dict[str,
    Any]]**

        Parse CLI tokens into positional and keyword endpoint
        arguments.

        :Parameters:
            *   **arguments** – Explicit argument vector; defaults to
                ``sys.argv``.

            *   **skip_first_arg** – Skip argv program name before
                parsing.

            *   **automatic_help_args** – Tokens recognized as help
                flags.

        :Returns:
            Tuple of parsed positional and keyword arguments.

    **abstractmethod set_calling_func(func:
    Callable[[Concatenate[EndpointProtocol, Callable[[P], R], P]], R])
    -> None**

        Set a custom invocation wrapper.

        :Parameters:
            **func** – Wrapper callable that controls endpoint
            invocation.

    **abstractmethod set_help_str(help_str: str) -> None**

        Set the endpoint-level descriptive help text.

        :Parameters:
            **help_str** – Plain text used as endpoint description.

**class endpoint.endpoints.NativeEndpoint(name: str, help_str: str =
'', function: Callable | None = None, *, calling_func:
Callable[[Concatenate[EndpointProtocol, Callable[[P], R], P]], R] |
None = None, parser: Parser | None = None)**

    Bases: `EndpointProtocol <#endpoint.endpoints.EndpointProtocol>`_

    Represents the endpoint of a trace from an argument structure
    object.

    The *EndPoint* class serves as a container for functions
    associated with a particular argument path, providing a way to
    call the function with predefined arguments and keyword arguments.

    :Variables:
        *   **_arguments** – Registered endpoint argument definitions.

        *   **_function** – Function executed when the endpoint is
            called.

    ``DEFAULT_PARSER``

        alias of `NativeParser
        <#endpoint.native_parser.NativeParser>`_

    **__init__(name: str, help_str: str = '', function: Callable |
    None = None, *, calling_func:
    Callable[[Concatenate[EndpointProtocol, Callable[[P], R], P]], R]
    | None = None, parser: Parser | None = None) -> None**

        Create a native endpoint.

        :Parameters:
            *   **name** – Endpoint/program display name.

            *   **help_str** – Endpoint description used in help text.

            *   **function** – Callable executed when parse succeeds.

            *   **calling_func** – Optional invocation wrapper around
                ``function``.

            *   **parser** – Custom parser instance; defaults to
                `DEFAULT_PARSER
                <#endpoint.endpoints.NativeEndpoint.DEFAULT_PARSER>`_.

    **add_argument(name: str, alternative_names: list[str] | None =
    None, letter: str | None = None, types:
    list[type[~endpoint.endpoints.D]] | None = None, default:
    ~endpoint.endpoints.D | ~endpoint.functional.NoDefault =
    <NoDefault Object>, choices: list[~endpoint.endpoints.D] | None =
    None, required: bool = False, positional_only: bool = False,
    kwarg_only: bool = False, help_: str = '', metavar: str | None =
    None, nargs: ~endpoint.native_parser.NArgsMode |
    ~endpoint.native_parser.NArgsOneOrMore |
    ~endpoint.native_parser.NArgsZeroOrMore |
    type[~endpoint.native_parser.NArgsOneOrMore] |
    type[~endpoint.native_parser.NArgsZeroOrMore] |
    ~endpoint.native_parser.NArgsModeNumber |
    ~endpoint.native_parser.NArgsMinMax = <function
    NArgsMode.ONE_OR_MORE>, checking_func:
    ~collections.abc.Callable[[~endpoint.native_parser.Argument,
    ~typing.Any], ~typing.Any |
    ~endpoint.native_parser.ArgumentParsingError] | None = None,
    automatically_reorder_arguments: bool = False) -> None**

        Register a new argument specification on the endpoint.

        :Parameters:
            *   **name** – Primary internal argument name.

            *   **alternative_names** – Optional long-form aliases.

            *   **letter** – Optional one-letter short flag.

            *   **types** – Allowed Python types for parsed values.

            *   **default** – Default value when not provided on the
                CLI.

            *   **choices** – Explicit allowed values.

            *   **required** – Whether parsing should fail when
                argument is missing.

            *   **positional_only** – Whether argument can only be
                provided positionally.

            *   **kwarg_only** – Whether argument can only be provided
                as a flag.

            *   **help** – Human-readable help description.

            *   **metavar** – Display name in usage/help output.

            *   **nargs** – Cardinality specification for consumed
                values.

            *   **checking_func** – Optional post-parse validation
                function.

            *   **automatically_reorder_arguments** – Reorder required
                arguments first.

        :Raises:
            **ValueError** – On incompatible argument mode
            combinations.

    **classmethod add_arguments(arguments: list[ArgumentAnalysis]) ->
    Callable**

    **call(args: list[Any], kwargs: dict[str, Any]) -> None**

        Execute the endpoint function with parsed arguments.

        :Parameters:
            *   **args** – Positional call arguments.

            *   **kwargs** – Keyword call arguments.

    **change_argument(name: str, automatically_reorder_arguments: bool
    = False, **kwargs: Unpack[ArgumentChanges]) -> None**

        Modify an existing argument definition.

        :Parameters:
            *   **name** – Name of the argument to update.

            *   **automatically_reorder_arguments** – Reorder required
                arguments first.

            *   **kwargs** – Argument fields to update.

        :Raises:
            **ValueError** – If no argument with ``name`` exists.

    **copy_arguments() -> list[`Argument
    <#endpoint.native_parser.Argument>`_]**

        Return a shallow copy of registered argument definitions.

        :Returns:
            Copy of internal argument list.

    **classmethod from_function(function: Callable, name: str,
    help_str: str = '', snakecase_replacement: str = '-',
    function_argument_ignore_prefix: str = '_',
    ignored_function_arguments: tuple[str, ...] = ('cls', 'self'), *,
    generate_shortforms_and_letters: bool = True, calling_func:
    Callable[[Concatenate[EndpointProtocol, Callable[[P], R], P]], R]
    | None = None, parser: Parser | None = None) -> Self**

        Create an endpoint by analyzing a callable signature.

        :Parameters:
            *   **function** – Source callable used to generate
                arguments.

            *   **name** – Endpoint/program display name.

            *   **help_str** – Explicit help override; inferred when
                empty.

            *   **snakecase_replacement** – Replacement for
                underscores in metavars.

            *   **function_argument_ignore_prefix** – What function
                arguments with prefix should be ignored.

            *   **ignored_function_arguments** – What argument names
                should be ignored.

            *   **generate_shortforms_and_letters** – Whether to
                auto-generate aliases.

            *   **calling_func** – Optional custom invocation wrapper.

            *   **parser** – Optional parser backend implementation.

        :Returns:
            Configured endpoint instance.

    **generate_help(prog: str = 'endpoint', automatic_help_args:
    tuple[str, ...] = ('-?', '-h', '--?', '--help'),
    automatic_help_type: Literal['native', 'argparse'] = 'native',
    width: int | None = None) -> str**

        Render argparse-like help text for this endpoint.

        :Parameters:
            *   **prog** – Program/command name shown in the usage
                line.

            *   **automatic_help_args** – Help tokens shown in usage
                output.

            *   **automatic_help_type** – If positional arguments
                should be under a different header than keyword
                arguments.

            *   **width** – Optional wrapping width; autodetected when
                ``None``.

        :Returns:
            Formatted endpoint help text.

    **get_function() -> None | Callable**

        Returns the function the endpoint will be calling. Can return
        None if no function was set.

    **get_help_str() -> str**

        Return endpoint-level description text.

        :Returns:
            Description used in help rendering.

    **guess_letters_and_shortforms(guess_letters_: bool = True,
    guess_prefix_shortforms_: bool = True, guess_shortforms_: bool =
    True) -> None**

        Populate aliases and optional letters for registered
        arguments.

        :Parameters:
            *   **guess_letters** – Enable single-letter guessing.

            *   **guess_prefix_shortforms** – Enable compact prefix
                alias guessing.

            *   **guess_shortforms** – Enable token-aware shortform
                guessing.

    **parse(arguments: list[str] | None = None, *, skip_first_arg:
    bool = True, automatic_help_args: tuple[str, ...] = ('-?', '-h',
    '--?', '--help'), automatic_help_type: Literal['native',
    'argparse'] = 'native') -> tuple[list[Any], dict[str, Any]]**

        Parse arguments, call endpoint function, and return parsed
        values.

        :Parameters:
            *   **arguments** – Explicit argv list; defaults to
                ``sys.argv``.

            *   **skip_first_arg** – Skip program path in argv.

            *   **automatic_help_args** – Tokens that trigger help
                output.

            *   **automatic_help_type** – If positional arguments
                should be under a different header than keyword
                arguments.

        :Returns:
            Tuple of parsed positional and keyword arguments.

    **set_calling_func(func: Callable | None) -> None**

        Set or clear the custom call wrapper.

        :Parameters:
            **func** – Wrapper callable or ``None`` to disable
            wrapping.

    **set_help_str(help_str: str) -> None**

        Set endpoint-level description text.

        :Parameters:
            **help_str** – Description used in help rendering.

    **to_argparse() -> ArgumentParser**

        Build a standalone ``argparse.ArgumentParser``.

        :Returns:
            Populated argparse parser mirroring this endpoint.

    **to_argparse_endpoint() -> `ArgparseEndpoint
    <#endpoint.endpoints.ArgparseEndpoint>`_**

        Build an `ArgparseEndpoint
        <#endpoint.endpoints.ArgparseEndpoint>`_ from current argument
        definitions.

        :Returns:
            Populated `ArgparseEndpoint
            <#endpoint.endpoints.ArgparseEndpoint>`_.


endpoint.functional module
==========================

Helpers for function signature analysis and type introspection.

**class endpoint.functional.Analysis(name: str, doc: str = '', help_:
str = '', arguments: list[ArgumentAnalysis] = <factory>, has_args:
bool = False, has_kwargs: bool = False, return_type: Any = None,
return_choices: Sequence[Any] = <factory>, return_doc_help: str =
'')**

    Bases: ``object``

    Structured summary for callable signature and docstring analysis.

    :Variables:
        *   **name** – Callable name.

        *   **doc** – Full callable docstring.

        *   **help** – Remaining general help text after parameter
            extraction.

        *   **arguments** – Parsed argument metadata.

        *   **has_args** – Whether the callable accepts ``*args``.

        *   **has_kwargs** – Whether the callable accepts
            ``**kwargs``.

        *   **return_type** – Parsed return type annotation.

        *   **return_choices** – Literal return choices, when
            constrained.

        *   **return_doc_help** – Return value help extracted from the
            docstring.

    **__init__(name: str, doc: str = '', help_: str = '', arguments:
    list[ArgumentAnalysis] = <factory>, has_args: bool = False,
    has_kwargs: bool = False, return_type: Any = None, return_choices:
    Sequence[Any] = <factory>, return_doc_help: str = '') -> None**

    ``arguments: list[`ArgumentAnalysis
    <#endpoint.functional.ArgumentAnalysis>`_]``

    ``doc: str``

    **classmethod from_dict(data: dict[str, Any]) -> `Analysis
    <#endpoint.functional.Analysis>`_**

        Create an `Analysis <#endpoint.functional.Analysis>`_ instance
        from a serialized dictionary.

        :Parameters:
            **data** – Mapping produced by `analyze_function()
            <#endpoint.functional.analyze_function>`_.

        :Returns:
            Materialized `Analysis <#endpoint.functional.Analysis>`_
            object.

    ``has_args: bool``

    ``has_kwargs: bool``

    ``help_: str``

    ``name: str``

    ``return_choices: Sequence[Any]``

    ``return_doc_help: str``

    ``return_type: Any``

    **to_dict() -> dict[str, Any]**

        Convert to the historical dictionary shape used by callers.

        :Returns:
            Dictionary with legacy key names for compatibility.

**class endpoint.functional.ArgumentAnalysis(name: str, default: Any |
NoDefault, choices: Sequence[Any] = <factory>, type: Any = None,
type_choices: Sequence[Any] = <factory>, doc_help: str = '', pos_only:
bool = False, kwarg_only: bool = False, is_arg: bool = False,
is_kwarg: bool = False)**

    Bases: ``object``

    Normalized metadata for a single analyzed callable argument.

    :Variables:
        *   **name** – Parameter name.

        *   **default** – Default value or `NoDefault
            <#endpoint.functional.NoDefault>`_.

        *   **choices** – Literal value choices, if constrained.

        *   **type** – Raw or normalized type annotation.

        *   **type_choices** – Candidate types extracted from unions.

        *   **doc_help** – Parameter help text extracted from the
            docstring.

        *   **pos_only** – Whether the parameter is positional-only.

        *   **kwarg_only** – Whether the parameter is keyword-only.

        *   **is_arg** – Whether the parameter originates from
            ``*args``.

        *   **is_kwarg** – Whether the parameter originates from
            ``**kwargs``.

    **__init__(name: str, default: Any | NoDefault, choices:
    Sequence[Any] = <factory>, type: Any = None, type_choices:
    Sequence[Any] = <factory>, doc_help: str = '', pos_only: bool =
    False, kwarg_only: bool = False, is_arg: bool = False, is_kwarg:
    bool = False) -> None**

    ``choices: Sequence[Any]``

    ``default: Any | `NoDefault <#endpoint.functional.NoDefault>`_``

    ``doc_help: str``

    ``is_arg: bool``

    ``is_kwarg: bool``

    ``kwarg_only: bool``

    ``name: str``

    ``pos_only: bool``

    ``type: Any``

    ``type_choices: Sequence[Any]``

**class endpoint.functional.BrokenType(base_type: Any, arguments:
tuple[Self, ...])**

    Bases: ``object``

    Structured representation of a possibly nested type annotation.

    :Variables:
        *   **base_type** – The root type or typing construct.

        *   **arguments** – Recursively broken child type arguments.

    **__init__(base_type: Any, arguments: tuple[Self, ...]) -> None**

    ``arguments: tuple[Self, ...]``

    ``base_type: Any``

**class endpoint.functional.NoDefault**

    Bases: ``object``

    Sentinel that marks parameters without an explicit default value.

**endpoint.functional.analyze_function(function: Callable, /,
break_types: bool = True, guess_types: bool = True) -> dict[str,
list[Any] | str | None]**

    Analyze callable parameters, defaults, and docstring-derived help.

    The return format is a dictionary for compatibility with existing
    code. Use `get_analysis() <#endpoint.functional.get_analysis>`_
    when you need the dataclass representation.

    :Parameters:
        *   **function** – Callable to inspect.

        *   **break_types** – Whether to normalize annotations via
            `break_type() <#endpoint.functional.break_type>`_.

        *   **guess_types** – Whether to infer missing annotations
            from defaults.

    :Returns:
        Dictionary containing callable and argument analysis data.

    :Raises:
        **ValueError** – If ``function`` is not a real function
        object.

**endpoint.functional.break_type(type_annotation: Any) -> `BrokenType
<#endpoint.functional.BrokenType>`_**

    Recursively normalize a typing annotation into `BrokenType
    <#endpoint.functional.BrokenType>`_.

    Leaves such as ``int`` or ``str`` are represented as a node
    without arguments. Generic and union constructs are expanded
    recursively into nested nodes.

    :Parameters:
        **type_annotation** – Annotation object to normalize.

    :Returns:
        Recursive `BrokenType <#endpoint.functional.BrokenType>`_ tree
        for the annotation.

**endpoint.functional.get_analysis(function: Callable, /, break_types:
bool = True) -> `Analysis <#endpoint.functional.Analysis>`_**

    Analyze a callable and return the dataclass-backed `Analysis
    <#endpoint.functional.Analysis>`_.

    :Parameters:
        *   **function** – Callable object or callable instance to
            analyze.

        *   **break_types** – Whether to normalize nested type
            annotations.

    :Returns:
        Structured `Analysis <#endpoint.functional.Analysis>`_ result.

**endpoint.functional.guess_type(value: B) -> `type
<#endpoint.functional.ArgumentAnalysis.type>`_[B]**

    Return the runtime type for a value.

    :Parameters:
        **value** – Value to inspect.

    :Returns:
        ``type(value)``.

**endpoint.functional.pretty_type(tp) -> str**

    Render a human-readable name for Python and typing objects.

    :Parameters:
        **tp** – Type object or typing annotation to format.

    :Returns:
        Readable type name, including generic arguments when
        available.


endpoint.interface module
=========================

**class endpoint.interface.Interface(interface_name: str,
default_endpoint_or_message: EndpointProtocol | Callable | str | None
= None, endpoint_calling_func: Callable[[Concatenate[EndpointProtocol,
Callable[[P], R], P]], R] | None = None, automatic_help_args:
tuple[str, ...] = ('-?', '-h', '--?', '--help'),
automatic_long_help_args: tuple[str, ...] = ('--?', '--help'),
help_separator: str = ' -> ', structure: _Node | None = None,
add_to_structure: bool = True, *, path_separator: str = '::',
function_argument_ignore_prefix: str = '_',
ignored_function_arguments: tuple[str, ...] = ('cls', 'self'),
generate_shortforms_and_letters: bool = True,
native_endpoint_default_parser: Parser | None = None)**

    Bases: ``object``

    Command router that maps CLI paths to endpoint parsers/callables.

    The interface keeps a command tree, resolves the best matching
    path prefix, and delegates remaining tokens to the selected
    endpoint parser.

    **__init__(interface_name: str, default_endpoint_or_message:
    EndpointProtocol | Callable | str | None = None,
    endpoint_calling_func: Callable[[Concatenate[EndpointProtocol,
    Callable[[P], R], P]], R] | None = None, automatic_help_args:
    tuple[str, ...] = ('-?', '-h', '--?', '--help'),
    automatic_long_help_args: tuple[str, ...] = ('--?', '--help'),
    help_separator: str = ' -> ', structure: _Node | None = None,
    add_to_structure: bool = True, *, path_separator: str = '::',
    function_argument_ignore_prefix: str = '_',
    ignored_function_arguments: tuple[str, ...] = ('cls', 'self'),
    generate_shortforms_and_letters: bool = True,
    native_endpoint_default_parser: Parser | None = None) -> None**

        Initialize interface configuration and root structure.

        :Parameters:
            *   **interface_name** – Root command name.

            *   **default_endpoint_or_message** – Default
                endpoint/callable/message for unmatched paths.

            *   **endpoint_calling_func** – Optional wrapper invoked
                around endpoint calls.

            *   **automatic_help_args** – Tokens that trigger built-in
                help output.

            *   **automatic_long_help_args** – Subset of help tokens
                that always request endpoint help.

            *   **help_separator** – Separator used in rendered
                path/help output.

            *   **structure** – Optional pre-built structure tree to
                adopt.

            *   **add_to_structure** – Whether unknown path segments
                may be created on registration.

            *   **path_separator** – Token separator used while
                registering paths.

            *   **function_argument_ignore_prefix** – The prefix of
                arguments that should be ignored while using
                .from_func

            *   **ignored_function_arguments** – What argument names
                should be ignored while using .from_func

            *   **generate_shortforms_and_letters** – Whether
                function-derived endpoints auto-generate aliases.

            *   **native_endpoint_default_parser** – Parser preset for
                auto-wrapped callables.

        :Returns:
            None.

        :Raises:
            **ValueError** – If long-help tokens are not included in
            ``automatic_help_args``.

    **parse_cli(arguments: list[str] | None = None, *, skip_first_arg:
    bool = True) -> tuple[str, tuple[list[Any], dict[str, Any]]]**

        Parse CLI input, dispatch path, and parse endpoint arguments.

        :Parameters:
            *   **arguments** – Raw CLI tokens, or ``None`` to use
                ``sys.argv``.

            *   **skip_first_arg** – Whether to skip first token
                during parsing.

        :Returns:
            ``(resolved_path, parsed_endpoint_arguments)``.

        :Raises:
            **SystemExit** – On automatic help output paths.

    **path(path: str, endpoint: EndpointProtocol | Callable | None =
    None, help_: str | None = None, *, replace_endpoint: bool = True)
    -> None**

        Register or update one command path endpoint.

        Non-endpoint callables are wrapped into ``NativeEndpoint``
        using this interface’s parser-generation options.

        :Parameters:
            *   **path** – Command path to register.

            *   **endpoint** – Endpoint object or callable.

            *   **help** – Optional path help text.

            *   **replace_endpoint** – Whether existing endpoint
                replacement is allowed.

        :Returns:
            None.

        :Raises:
            `StructureError <#endpoint.structure.StructureError>`_ –
            If registration violates structure constraints.


endpoint.native_parser module
=============================

**class endpoint.native_parser.Argument(name: str, alternative_names:
list[str], letter: str | None, type: type[C], broken_type: BrokenType,
default: C | NoDefault, choices: list[C], required: bool,
positional_only: bool, kwarg_only: bool, help: str, metavar: str,
nargs: MIN_MAX, checking_func: Callable[[Argument, Any], Any |
ArgumentParsingError] | None)**

    Bases: ``object``

    Normalized endpoint argument metadata.

    Instances of this dataclass are shared by parser implementations
    to describe accepted names, expected types, defaults, nargs
    constraints, and rendering hints for help text.

    **__init__(name: str, alternative_names: list[str], letter: str |
    None, type: type[C], broken_type: BrokenType, default: C |
    NoDefault, choices: list[C], required: bool, positional_only:
    bool, kwarg_only: bool, help: str, metavar: str, nargs: MIN_MAX,
    checking_func: Callable[[Argument, Any], Any |
    ArgumentParsingError] | None) -> None**

    ``alternative_names: list[str]``

    **as_readable() -> str**

        Return short debug representation.

        :Returns:
            Human-readable argument identifier.

    ``broken_type: `BrokenType <#endpoint.functional.BrokenType>`_``

    ``checking_func: Callable[[`Argument
    <#endpoint.native_parser.Argument>`_, Any], Any |
    `ArgumentParsingError
    <#endpoint.native_parser.ArgumentParsingError>`_] | None``

    ``choices: list[C]``

    ``default: C | `NoDefault <#endpoint.functional.NoDefault>`_``

    ``help: str``

    ``kwarg_only: bool``

    **left_column(split_positionals: bool) -> str**

        Build left help-column text.

        :Returns:
            Left-column string.

    ``letter: str | None``

    **meta_parts() -> list[str]**

        Build metadata parts for help output.

        :Returns:
            Metadata parts.

    ``metavar: str``

    ``name: str``

    ``nargs: MIN_MAX``

    **option_names() -> str**

        Build formatted option aliases.

        :Returns:
            Comma-separated option names.

    ``positional_only: bool``

    ``required: bool``

    **right_column(split_positionals: bool) -> str**

        Build right help-column text.

        :Returns:
            Right-column string.

    ``type: `type <#endpoint.native_parser.Argument.type>`_[C]``

    **usage_fragment() -> str**

        Build usage-line fragment for this argument.

        :Returns:
            Usage fragment string.

**exception endpoint.native_parser.ArgumentParsingError(message: str,
severity: ParsingErrorSeverity = ParsingErrorSeverity.DOES_NOT_APPLY,
stream: TokenStream | None = None)**

    Bases: ``Exception``

    Exception raised when an error occurs during argument parsing.

    This exception is used to indicate issues while tokenizing/parsing
    CLI input. It carries an optional stream snapshot so callers can
    present precise diagnostics to users.

    :Parameters:
        *   **message** – Human-readable error message.

        *   **severity** – Parsing severity used for recovery
            decisions.

        *   **stream** – Optional stream position context.

    :Returns:
        None.

    **__init__(message: str, severity: ParsingErrorSeverity =
    ParsingErrorSeverity.DOES_NOT_APPLY, stream: TokenStream | None =
    None) -> None**

        Initialize parsing error object.

        :Parameters:
            *   **message** – Human-readable error message.

            *   **severity** – Recovery/continuation severity hint.

            *   **stream** – Optional token stream snapshot.

        :Returns:
            None.

    ``message: str``

    **raise_() -> Self**

        Raise immediately for fatal severities.

        :Returns:
            ``self`` when non-fatal.

        :Raises:
            `ArgumentParsingError
            <#endpoint.native_parser.ArgumentParsingError>`_ – If
            severity is invalid-state.

    ``severity: ParsingErrorSeverity``

    **show() -> str**

        Render inline stream pointer if available.

        :Returns:
            Stream visualization or empty string.

    ``stream: `TokenStream <#endpoint.native_parser.TokenStream>`_ |
    None``

**class endpoint.native_parser.NArgsMode(*values)**

    Bases: ``Enum``

    Nargs mode definitions used by endpoint arguments.

    **static MIN_MAX(min_: int, max_: int, spec: NArgsSpec |
    NArgsSpecNumber = NArgsSpec.FEW) -> NArgsMinMax**

    **static NUMBER(n: int) -> NArgsModeNumber**

    ``ONE = 1``

    **static ONE_OR_MORE(spec: NArgsSpec | NArgsSpecNumber) ->
    NArgsOneOrMore**

    **static ZERO_OR_MORE(spec: NArgsSpec | NArgsSpecNumber) ->
    NArgsZeroOrMore**

    ``ZERO_OR_ONE = 2``

**class endpoint.native_parser.NArgsSpec(*values)**

    Bases: ``Enum``

    Qualitative argument-count specifier.

    Used together with `NArgsMode.MIN_MAX
    <#endpoint.native_parser.NArgsMode.MIN_MAX>`_ to express whether a
    parser should prefer few or many values when an exact count is not
    fixed.

    ``FEW = 1``

    ``MANY = 2``

    **static NUMBER(n: int | None) -> NArgsSpecNumber**

**class
endpoint.native_parser.NativeIterableParserFragment(parse_python_types:
bool = True, error_if_unsure: bool = True, convert_to_type: type[Any]
= <class 'list'>, assignment_tokens: str = ':=', brackets: dict[str,
str] | None=None)**

    Bases: `NativeParserFragment
    <#endpoint.native_parser.NativeParserFragment>`_

    Parse comma-separated iterable-like values.

    Handles escaped characters, quoted strings, and nested bracket
    blocks.

    **__init__(parse_python_types: bool = True, error_if_unsure: bool
    = True, convert_to_type: type[Any] = <class 'list'>,
    assignment_tokens: str = ':=', brackets: dict[str, str] |
    None=None) -> None**

**class endpoint.native_parser.NativeParser(enabled_flags:
NativeParserEnabledFlags)**

    Bases: `Parser <#endpoint.native_parser.Parser>`_

    Full-featured deterministic endpoint parser.

    This parser tokenizes CLI text, resolves argument names/aliases,
    applies type fragments, and enforces required/default/nargs
    behavior.

    ``IS_FULLY_FEATURED: bool = True``

    **__init__(enabled_flags: NativeParserEnabledFlags) -> None**

        Initialize parser and fragment instances from enabled flags.

        :Parameters:
            **enabled_flags** – Parser and fragment configuration
            values.

        :Returns:
            None.

    **explain_flag(flag_name: str) -> str**

        Return a human-readable explanation for one parser flag.

        :Parameters:
            **flag_name** – Flag to explain.

        :Returns:
            Description string.

        :Raises:
            **ValueError** – If flag is unknown.

    **list_known_flags() -> dict[str, `type
    <#endpoint.functional.ArgumentAnalysis.type>`_[Any]]**

        Discover runtime-supported flag names and their value types.

        :Returns:
            Flag-name/type mapping.

    **parse_args(args: list[str], arguments: list[Argument],
    endpoint_path: str, endpoint_help_func: Callable[[], str],
    arg_arg: Argument | None = None, kwarg_arg: ArgumentAnalysis |
    None = None) -> tuple[list[Any], dict[str, Any]]**

        Parse CLI tokens against endpoint argument definitions.

        :Parameters:
            *   **args** – Raw CLI token list.

            *   **arguments** – Argument metadata for target endpoint.

            *   **endpoint_path** – Endpoint identifier used in
                diagnostics.

            *   **kwarg_arg** – What is used to parse extra kwargs.

        :Returns:
            Parsed ``(positionals, kwargs)``.

        :Raises:
            `ArgumentParsingError
            <#endpoint.native_parser.ArgumentParsingError>`_ – On
            unrecoverable parse failures.

    ``parsers: dict[`type
    <#endpoint.functional.ArgumentAnalysis.type>`_[E],
    `NativeParserFragment
    <#endpoint.native_parser.NativeParserFragment>`_[E]]``

**class endpoint.native_parser.NativeParserFragment**

    Bases: ``Generic``[``X``]

    Base fragment for parsing one logical value type.

    A fragment receives raw token lists for a single argument and
    returns either a parsed value or `ArgumentParsingError
    <#endpoint.native_parser.ArgumentParsingError>`_.

    ``REPLACE: bool = False``

    ``REPLACE_WITH_SET: bool = False``

    **iter(input_: X, composite_type: BrokenType) ->
    Iterable[tuple[Any, str | list[str], tuple[`BrokenType
    <#endpoint.functional.BrokenType>`_, ...]]]**

        Iterate composite members or raise for scalar fragments.

    **parse(input_lst: list, last_failed: bool) -> X |
    `ArgumentParsingError
    <#endpoint.native_parser.ArgumentParsingError>`_**

        Parse value candidate using fragment implementation.

    **set(input_: X, to_set: list[tuple[Any, Any]]) -> None | X**

        Apply one or more recursive replacements to composite value.

**class endpoint.native_parser.Parser(enabled_flags: dict[str, Any])**

    Bases: ``object``

    Abstract parser interface for endpoint argument parsing.

    Concrete parsers implement this contract to expose supported
    flags, explain configuration options, and parse CLI tokens into
    positional and keyword values.

    ``IS_FULLY_FEATURED: bool = False``

    **abstractmethod __init__(enabled_flags: dict[str, Any]) -> None**

        Initialize parser instance.

        :Parameters:
            **enabled_flags** – Parser-specific flags.

        :Returns:
            None.

    **abstractmethod explain_flag(flag_name: str) -> str**

        Explain a parser flag.

        :Parameters:
            **flag_name** – Flag name to explain.

        :Returns:
            Human-readable flag description.

    **abstractmethod list_known_flags() -> dict[str, `type
    <#endpoint.functional.ArgumentAnalysis.type>`_[Any]]**

        List supported parser flags.

        :Returns:
            Mapping of flag names to expected value types.

    **abstractmethod parse_args(args: list[str], arguments:
    list[Argument], endpoint_path: str, endpoint_help_func:
    Callable[[], str]) -> tuple[list[Any], dict[str, Any]]**

        Parse CLI arguments.

        :Parameters:
            *   **args** – Raw CLI tokens.

            *   **arguments** – Endpoint argument definitions.

            *   **endpoint_path** – Endpoint identifier for
                diagnostics.

            *   **endpoint_help_func** – Endpoint help in case of
                error.

        :Returns:
            Parsed ``(positional, keyword)`` values.

**class endpoint.native_parser.TokenStream(base_string: str)**

    Bases: ``object``

    Mutable cursor over a source string used by parser fragments.

    **__init__(base_string: str) -> None**

        Initialize stream.

        :Parameters:
            **base_string** – Source text to read.

        :Returns:
            None.

    **consume(i: int = 1) -> str | None**

        Consume one or more characters.

        :Parameters:
            **i** – Number of characters to include in returned token.

        :Returns:
            Consumed token, or ``None`` at EOF.

    **consume_remaining() -> str**

        Return unconsumed remainder without moving cursor.

    **copy() -> Self**

        Create shallow copy preserving current index.

        :Returns:
            Copied token stream.

    **get_base_string() -> str**

        Return original source string.

    **get_index() -> int**

        Return current cursor index.

    **restart() -> None**

        Reset stream cursor to start.

    **reverse(i: int = 1) -> bool**

        Move cursor backward.

        :Parameters:
            **i** – Number of characters to rewind.

        :Returns:
            ``True`` if rewind succeeded for at least one char.

    **set_index(index: int) -> None**

        Set cursor index.

        :Parameters:
            **index** – New absolute cursor position.

        :Returns:
            None.

    **show() -> str**

        Render source with current cursor marker.

        :Returns:
            Marked string representation.


endpoint.parser_collection module
=================================

**class endpoint.parser_collection.ArgparseParser(**kwargs)**

    Bases: ``Type1Parser``

    Compatibility parser backed by ``argparse``.

    Deprecated since version ArgparseParser: is deprecated. Use
    ``ArgparseEndpoint``.

    Supported behavior includes:

    *   ``--name value`` and ``--name=value``

    *   short option letters when configured

    *   choices/default/required enforcement

    *   boolean presence flags with optional explicit values

    **__init__(enabled_flags: dict[str, Any]) -> None**

        Initialize argparse-backed parser.

        :Parameters:
            **enabled_flags** – Runtime parser flags.

        :Returns:
            None.

    **explain_flag(flag_name: str) -> str**

        Explain one parser flag.

        :Parameters:
            **flag_name** – Flag name.

        :Returns:
            Description text.

        :Raises:
            **ValueError** – If flag is unknown.

    **list_known_flags() -> dict[str, `type
    <#endpoint.functional.ArgumentAnalysis.type>`_[Any]]**

        Return supported configuration flags.

    **parse_args(args: list[str], arguments: list[Argument],
    endpoint_path: str, endpoint_help_func: Callable[[], str]) ->
    tuple[list[Any], dict[str, Any]]**

        Parse tokens using stdlib argparse.

        :Parameters:
            *   **args** – Raw CLI tokens.

            *   **arguments** – Declared argument metadata.

            *   **endpoint_path** – Endpoint identifier for
                diagnostics.

        :Returns:
            Parsed ``(positionals, kwargs)``.

**exception endpoint.parser_collection.ArgumentParsingError(message:
str, idx: int | None = None, endpoint_path: str | None = None)**

    Bases: ``Exception``

    Parser-collection argument parsing error.

    :Parameters:
        *   **message** – Human-readable error description.

        *   **idx** – Optional token index where the error occurred.

        *   **endpoint_path** – Optional endpoint identifier.

    :Returns:
        None.

    **__init__(message: str, idx: int | None = None, endpoint_path:
    str | None = None) -> None**

    ``endpoint_path: str | None = None``

    ``idx: int | None = None``

    ``message: str``

**class endpoint.parser_collection.FastParser(enabled_flags: dict[str,
Any])**

    Bases: `Parser <#endpoint.native_parser.Parser>`_

    High-throughput parser with minimal branching and strict syntax.

    Grammar:

    *   ``--name=value``

    *   ``-x=value``

    *   ``--flag`` / ``-f`` for booleans

    *   positionals in declared order (when enabled)

    Design focus:

    *   one-pass processing

    *   low branching overhead

    *   minimal recovery logic

    **__init__(enabled_flags: dict[str, Any]) -> None**

        Initialize fast parser.

        :Parameters:
            **enabled_flags** – Runtime parser flags.

        :Returns:
            None.

    **explain_flag(flag_name: str) -> str**

        Explain one parser flag.

        :Parameters:
            **flag_name** – Flag name.

        :Returns:
            Description text.

        :Raises:
            **ValueError** – If flag is unknown.

    **list_known_flags() -> dict[str, `type
    <#endpoint.functional.ArgumentAnalysis.type>`_[Any]]**

        Return supported configuration flags.

    **parse_args(args: list[str], arguments: list[Argument],
    endpoint_path: str, endpoint_help_func: Callable[[], str]) ->
    tuple[list[Any], dict[str, Any]]**

        Parse tokens using the optimized fast-path grammar.

        :Parameters:
            *   **args** – Raw CLI tokens.

            *   **arguments** – Declared argument metadata.

            *   **endpoint_path** – Endpoint identifier for
                diagnostics.

        :Returns:
            Parsed ``(positionals, kwargs)``.

**class endpoint.parser_collection.LightParser(enabled_flags:
dict[str, Any])**

    Bases: ``Type1Parser``

    Simple option/positional parser with lightweight coercion.

    **__init__(enabled_flags: dict[str, Any]) -> None**

        Initialize parser flags.

        :Parameters:
            **enabled_flags** – Runtime parser flags.

        :Returns:
            None.

    ``allow_combined_short: bool``

    **explain_flag(flag_name: str) -> str**

        Explain one parser flag.

        :Parameters:
            **flag_name** – Flag name.

        :Returns:
            Description text.

        :Raises:
            **ValueError** – If flag is unknown.

    **list_known_flags() -> dict[str, `type
    <#endpoint.functional.ArgumentAnalysis.type>`_[Any]]**

        Return supported configuration flags.

    **parse_args(args: list[str], arguments: list[Argument],
    endpoint_path: str, endpoint_help_func: Callable[[], str]) ->
    tuple[list[Any], dict[str, Any]]**

        Parse tokens using long/short options and positionals.

        :Parameters:
            *   **args** – Raw CLI tokens.

            *   **arguments** – Declared argument metadata.

            *   **endpoint_path** – Endpoint identifier for
                diagnostics.

        :Returns:
            Parsed ``(positionals, kwargs)``.

    ``smart_typing: bool``

**class endpoint.parser_collection.StrictDFAParser(enabled_flags:
dict[str, Any])**

    Bases: `Parser <#endpoint.native_parser.Parser>`_

    Deterministic finite-state parser with strict option grammar.

    **__init__(enabled_flags: dict[str, Any]) -> None**

        Initialize DFA parser from merged defaults and overrides.

        :Parameters:
            **enabled_flags** – Runtime parser flags.

        :Returns:
            None.

    **explain_flag(flag_name: str) -> str**

        Explain one parser flag.

        :Parameters:
            **flag_name** – Flag name.

        :Returns:
            Description text.

        :Raises:
            **ValueError** – If flag is unknown.

    **list_known_flags() -> dict[str, `type
    <#endpoint.functional.ArgumentAnalysis.type>`_[Any]]**

        Return supported configuration flags.

    **parse_args(args: list[str], arguments: list[Argument],
    endpoint_path: str, endpoint_help_func: Callable[[], str]) ->
    tuple[list[Any], dict[str, Any]]**

        Parse tokens with strict DFA-style rules.

        :Parameters:
            *   **args** – Raw CLI tokens.

            *   **arguments** – Declared argument metadata.

            *   **endpoint_path** – Endpoint identifier for
                diagnostics.

        :Returns:
            Parsed ``(positionals, kwargs)``.

**class endpoint.parser_collection.TinyParser(enabled_flags: dict[str,
Any])**

    Bases: `Parser <#endpoint.native_parser.Parser>`_

    Minimal parser variant with compact logic and no custom flags.

    **__init__(enabled_flags: dict[str, Any]) -> None**

        Initialize tiny parser.

        :Parameters:
            **enabled_flags** – Runtime parser flags (currently
            unused).

        :Returns:
            None.

    **explain_flag(flag_name: str) -> str**

        Explain one parser flag.

        :Parameters:
            **flag_name** – Flag name.

        :Raises:
            **ValueError** – Always, because this parser has no flags.

    **list_known_flags() -> dict[str, `type
    <#endpoint.functional.ArgumentAnalysis.type>`_[Any]]**

        Return supported configuration flags.

    **parse_args(args: list[str], arguments: list[Argument],
    endpoint_path: str, endpoint_help_func: Callable[[], str]) ->
    tuple[list[Any], dict[str, Any]]**

        Parse tokens using tiny parser rules.

        :Parameters:
            *   **args** – Raw CLI tokens.

            *   **arguments** – Declared argument metadata.

            *   **endpoint_path** – Endpoint identifier for
                diagnostics.

        :Returns:
            Parsed ``(positionals, kwargs)``.

**class endpoint.parser_collection.TokenStreamParser(enabled_flags:
dict[str, Any])**

    Bases: ``Type1Parser``

    Feature-rich token-stream parser.

    This implementation focuses on broad CLI compatibility while
    remaining independent from the other parser implementations in
    this module.

    ``IS_FULLY_FEATURED: bool = True``

    **__init__(enabled_flags: dict[str, Any]) -> None**

        Initialize stream parser flags.

        :Parameters:
            **enabled_flags** – Runtime parser flags.

        :Returns:
            None.

    ``allow_combined_short: bool``

    ``allow_inline_short_value: bool``

    ``allow_long_equals: bool``

    ``allow_negative_bool_forms: bool``

    ``allow_short_equals: bool``

    ``allow_values_starting_with_dash: bool``

    ``duplicate_policy: str``

    ``enforce_kwarg_only: bool``

    ``enforce_positional_only: bool``

    **explain_flag(flag_name: str) -> str**

        Explain one parser flag.

        :Parameters:
            **flag_name** – Flag name.

        :Returns:
            Description text.

        :Raises:
            **ValueError** – If flag is unknown.

    ``interleaved: bool``

    **list_known_flags() -> dict[str, `type
    <#endpoint.functional.ArgumentAnalysis.type>`_[Any]]**

        Return supported configuration flags.

    ``option_terminator: str``

    **parse_args(args: list[str], arguments: list[Argument],
    endpoint_path: str, endpoint_help_func: Callable[[], str]) ->
    tuple[list[Any], dict[str, Any]]**

        Parse tokens with stream semantics and advanced option
        handling.

        :Parameters:
            *   **args** – Raw CLI tokens.

            *   **arguments** – Declared argument metadata.

            *   **endpoint_path** – Endpoint identifier for
                diagnostics.

        :Returns:
            Parsed ``(positionals, kwargs)``.

    ``parse_literal_values: bool``

    ``repeatable: bool``

    ``unknown_as_positional: bool``


endpoint.str_guess module
=========================

**endpoint.str_guess.guess_letters(arguments: list[str]) -> dict[str,
str]**

    Assign a single-letter shortcut per argument where possible.

    The function scans each argument left-to-right and picks the first
    character that is not already assigned to a previous argument.
    Arguments that cannot be assigned a unique character receive an
    empty string.

    :Parameters:
        **arguments** – Argument names to inspect.

    :Returns:
        Mapping of argument names to single-letter shortcuts.

**endpoint.str_guess.guess_prefix_shortforms(arguments: list[str],
min_len: int = 2) -> dict[str, str]**

    Build unique prefixes for argument names.

    Each argument is mapped to the shortest available prefix that is
    not already used by a previously processed argument while also
    respecting ``min_len`` as a lower bound.

    :Parameters:
        *   **arguments** – Argument names to abbreviate.

        *   **min_len** – Minimum preferred prefix length.

    :Returns:
        Mapping of original argument names to unique prefixes.

**endpoint.str_guess.guess_shortforms(arguments: list[str], *,
soft_min: int = 3, soft_max: int = 4) -> dict[str, str]**

    Derive stable, readable, and unique short forms for arguments.

    The algorithm treats ``soft_min`` and ``soft_max`` as preferences:
    abbreviations begin near these bounds, but colliding entries are
    grown past ``soft_max`` when needed to restore uniqueness. Growth
    is applied to later tokens first (for example ``output-file`` vs
    ``output-format``), then to the first token, and finally to full
    tokens as a last resort.

    :Parameters:
        *   **arguments** – Argument names to abbreviate.

        *   **soft_min** – Preferred minimum abbreviation length.

        *   **soft_max** – Preferred maximum abbreviation length
            before expansion.

    :Returns:
        Mapping of original argument names to unique abbreviations.


endpoint.structure module
=========================

**endpoint.structure.Structure(name: str) -> _Node**

    Create a new structure with one named base command node.

    :Parameters:
        **name** – Root command name.

    :Returns:
        Root wrapper node.

**exception endpoint.structure.StructureError(message: str)**

    Bases: ``Exception``

    Raised when command-tree structure operations fail.

    **__init__(message: str) -> None**

        Initialize structure error.

        :Parameters:
            **message** – Human-readable failure reason.

        :Returns:
            None.

**endpoint.structure.add_command_to_structure(command_path: str,
help_: str | None, endpoint: EndpointProtocol | None = None,
structure: _Node | None = None, *, create_path: bool = True,
replace_endpoint: bool = False, separator: str = '::') -> _Node**

    Insert/update a command path in the structure tree.

    :Parameters:
        *   **command_path** – Path to add.

        *   **help** – Optional help text for terminal node.

        *   **endpoint** – Endpoint to attach.

        *   **structure** – Existing structure root, or ``None`` for a
            new tree.

        *   **create_path** – Whether missing intermediate segments
            may be created.

        *   **replace_endpoint** – Whether existing endpoint may be
            overwritten.

        *   **separator** – Path separator.

    :Returns:
        Updated structure root.

    :Raises:
        `StructureError <#endpoint.structure.StructureError>`_ – If
        path is invalid or disallowed by options.

**endpoint.structure.rename_structure(structure: _Node, new_name: str)
-> None**

    Rename top-level command key in structure.

    :Parameters:
        *   **structure** – Structure root node.

        *   **new_name** – Replacement root key.

    :Returns:
        None.

**endpoint.structure.structure_help(structure: _Node, *, separator:
str = ' -> ', show_help_args: bool = False) -> str**

    Render command-tree help output.

    The tree is interpreted as a command hierarchy:

        root -> base -> (tree nodes…)* -> leaf nodes…

    *   The root node and the base node occur only once.

    *   Any deeper nodes may occur multiple times.

    *   A node is considered a *leaf command* if it has content
        (*get_content() is not None*).

    *   The displayed command path is built by joining node names with
        *separator* (e.g. “root::base::sub::cmd”).

    :Parameters:
        *   **structure** – Root ``_Node`` of command structure.

        *   **separator** – Separator used for displayed command
            paths.

        *   **show_help_args** – If automatic help args for endpoints
            should be shown.

    :Returns:
        Formatted multi-line command help text.


Module contents
===============

TBA

**class endpoint.ArgparseEndpoint(*, prog: str = 'endpoint',
description: str | None = None, add_help: bool = False)**

    Bases: `EndpointProtocol <#endpoint.endpoints.EndpointProtocol>`_

    Adapter implementing ``EndpointProtocol`` on top of argparse.

    The wrapper keeps a stable endpoint API while delegating parsing
    behavior to ``argparse.ArgumentParser``.

    **__init__(*, prog: str = 'endpoint', description: str | None =
    None, add_help: bool = False) -> None**

        Create an argparse-backed endpoint.

        :Parameters:
            *   **prog** – Program name used by argparse help output.

            *   **description** – Optional argparse description text.

            *   **add_help** – Whether argparse should auto-add
                ``-h/--help``.

    **add_argument(*args, **kwargs) -> None**

        Delegate argument registration to underlying argparse parser.

    **call(args: tuple[Any], kwargs: dict[str, Any]) -> None**

        Execute the configured callback with parsed values.

        :Parameters:
            *   **args** – Positional values passed to callback.

            *   **kwargs** – Keyword values passed to callback.

    **clear_implicit_argument_defaults() -> None**

        Remove all stored implicit defaults.

    **generate_help(prog: str = 'endpoint', automatic_help_args:
    tuple[str, ...] = ('-?', '-h', '--?', '--help')) -> str**

        Generate help output for the wrapped argparse parser.

        :Parameters:
            *   **prog** – Program name override for formatter
                compatibility.

            *   **automatic_help_args** – Unused compatibility
                parameter.

        :Returns:
            Generated help text.

    **get_argparse() -> ArgumentParser**

        Expose the underlying argparse parser instance.

        :Returns:
            Wrapped ``ArgumentParser``.

    **get_function() -> None | Callable**

        Returns the function the endpoint will be calling. Can return
        None if no function was set.

    **get_help_str() -> str**

        Return custom prepended help text.

        :Returns:
            Endpoint help prefix.

    **parse(arguments: list[str] | None = None, *, skip_first_arg:
    bool = True, automatic_help_args: tuple[str, ...] = ('-?', '-h',
    '--?', '--help')) -> tuple[list[Any], dict[str, Any]]**

        Parse argv with argparse and invoke callback when configured.

        :Parameters:
            *   **arguments** – Explicit argv list; defaults to
                ``sys.argv``.

            *   **skip_first_arg** – Skip program path token.

            *   **automatic_help_args** – Tokens that trigger
                help-return shortcut.

        :Returns:
            Tuple of positional values (always empty) and parsed
            kwargs.

    **set_argparse(parser: ArgumentParser) -> None**

        Replace the wrapped argparse parser.

        :Parameters:
            **parser** – Parser instance to wrap.

    **set_calling_func(func: Callable | None) -> None**

        Set the callback executed after parsing.

        :Parameters:
            **func** – Callable receiving parsed args and kwargs.

    **set_help_str(help_str: str) -> None**

        Set custom prepended help text.

        :Parameters:
            **help_str** – Text prepended before argparse help output.

    **set_implicit_argument_default(arg_name: str, default: Any) ->
    None**

        Store fallback default for mixed positional/keyword argument
        cases.

        :Parameters:
            *   **arg_name** – Argument destination name.

            *   **default** – Value used when argparse suppresses the
                destination.

    **set_implicit_argument_type(arg_name: str, default: Any) ->
    None**

        Store type for mixed positional/keyword argument cases.

        :Parameters:
            *   **arg_name** – Argument destination name.

            *   **default** – Type used when argparse “cannot” convert
                the type due to a bug.

**class endpoint.Interface(interface_name: str,
default_endpoint_or_message: EndpointProtocol | Callable | str | None
= None, endpoint_calling_func: Callable[[Concatenate[EndpointProtocol,
Callable[[P], R], P]], R] | None = None, automatic_help_args:
tuple[str, ...] = ('-?', '-h', '--?', '--help'),
automatic_long_help_args: tuple[str, ...] = ('--?', '--help'),
help_separator: str = ' -> ', structure: _Node | None = None,
add_to_structure: bool = True, *, path_separator: str = '::',
function_argument_ignore_prefix: str = '_',
ignored_function_arguments: tuple[str, ...] = ('cls', 'self'),
generate_shortforms_and_letters: bool = True,
native_endpoint_default_parser: Parser | None = None)**

    Bases: ``object``

    Command router that maps CLI paths to endpoint parsers/callables.

    The interface keeps a command tree, resolves the best matching
    path prefix, and delegates remaining tokens to the selected
    endpoint parser.

    **__init__(interface_name: str, default_endpoint_or_message:
    EndpointProtocol | Callable | str | None = None,
    endpoint_calling_func: Callable[[Concatenate[EndpointProtocol,
    Callable[[P], R], P]], R] | None = None, automatic_help_args:
    tuple[str, ...] = ('-?', '-h', '--?', '--help'),
    automatic_long_help_args: tuple[str, ...] = ('--?', '--help'),
    help_separator: str = ' -> ', structure: _Node | None = None,
    add_to_structure: bool = True, *, path_separator: str = '::',
    function_argument_ignore_prefix: str = '_',
    ignored_function_arguments: tuple[str, ...] = ('cls', 'self'),
    generate_shortforms_and_letters: bool = True,
    native_endpoint_default_parser: Parser | None = None) -> None**

        Initialize interface configuration and root structure.

        :Parameters:
            *   **interface_name** – Root command name.

            *   **default_endpoint_or_message** – Default
                endpoint/callable/message for unmatched paths.

            *   **endpoint_calling_func** – Optional wrapper invoked
                around endpoint calls.

            *   **automatic_help_args** – Tokens that trigger built-in
                help output.

            *   **automatic_long_help_args** – Subset of help tokens
                that always request endpoint help.

            *   **help_separator** – Separator used in rendered
                path/help output.

            *   **structure** – Optional pre-built structure tree to
                adopt.

            *   **add_to_structure** – Whether unknown path segments
                may be created on registration.

            *   **path_separator** – Token separator used while
                registering paths.

            *   **function_argument_ignore_prefix** – The prefix of
                arguments that should be ignored while using
                .from_func

            *   **ignored_function_arguments** – What argument names
                should be ignored while using .from_func

            *   **generate_shortforms_and_letters** – Whether
                function-derived endpoints auto-generate aliases.

            *   **native_endpoint_default_parser** – Parser preset for
                auto-wrapped callables.

        :Returns:
            None.

        :Raises:
            **ValueError** – If long-help tokens are not included in
            ``automatic_help_args``.

    **parse_cli(arguments: list[str] | None = None, *, skip_first_arg:
    bool = True) -> tuple[str, tuple[list[Any], dict[str, Any]]]**

        Parse CLI input, dispatch path, and parse endpoint arguments.

        :Parameters:
            *   **arguments** – Raw CLI tokens, or ``None`` to use
                ``sys.argv``.

            *   **skip_first_arg** – Whether to skip first token
                during parsing.

        :Returns:
            ``(resolved_path, parsed_endpoint_arguments)``.

        :Raises:
            **SystemExit** – On automatic help output paths.

    **path(path: str, endpoint: EndpointProtocol | Callable | None =
    None, help_: str | None = None, *, replace_endpoint: bool = True)
    -> None**

        Register or update one command path endpoint.

        Non-endpoint callables are wrapped into `NativeEndpoint
        <#endpoint.NativeEndpoint>`_ using this interface’s
        parser-generation options.

        :Parameters:
            *   **path** – Command path to register.

            *   **endpoint** – Endpoint object or callable.

            *   **help** – Optional path help text.

            *   **replace_endpoint** – Whether existing endpoint
                replacement is allowed.

        :Returns:
            None.

        :Raises:
            `StructureError <#endpoint.structure.StructureError>`_ –
            If registration violates structure constraints.

**class endpoint.NativeEndpoint(name: str, help_str: str = '',
function: Callable | None = None, *, calling_func:
Callable[[Concatenate[EndpointProtocol, Callable[[P], R], P]], R] |
None = None, parser: Parser | None = None)**

    Bases: `EndpointProtocol <#endpoint.endpoints.EndpointProtocol>`_

    Represents the endpoint of a trace from an argument structure
    object.

    The *EndPoint* class serves as a container for functions
    associated with a particular argument path, providing a way to
    call the function with predefined arguments and keyword arguments.

    :Variables:
        *   **_arguments** – Registered endpoint argument definitions.

        *   **_function** – Function executed when the endpoint is
            called.

    ``DEFAULT_PARSER``

        alias of `NativeParser
        <#endpoint.native_parser.NativeParser>`_

    **__init__(name: str, help_str: str = '', function: Callable |
    None = None, *, calling_func:
    Callable[[Concatenate[EndpointProtocol, Callable[[P], R], P]], R]
    | None = None, parser: Parser | None = None) -> None**

        Create a native endpoint.

        :Parameters:
            *   **name** – Endpoint/program display name.

            *   **help_str** – Endpoint description used in help text.

            *   **function** – Callable executed when parse succeeds.

            *   **calling_func** – Optional invocation wrapper around
                ``function``.

            *   **parser** – Custom parser instance; defaults to
                `DEFAULT_PARSER
                <#endpoint.NativeEndpoint.DEFAULT_PARSER>`_.

    **add_argument(name: str, alternative_names: list[str] | None =
    None, letter: str | None = None, types:
    list[type[~endpoint.endpoints.D]] | None = None, default:
    ~endpoint.endpoints.D | ~endpoint.functional.NoDefault =
    <NoDefault Object>, choices: list[~endpoint.endpoints.D] | None =
    None, required: bool = False, positional_only: bool = False,
    kwarg_only: bool = False, help_: str = '', metavar: str | None =
    None, nargs: ~endpoint.native_parser.NArgsMode |
    ~endpoint.native_parser.NArgsOneOrMore |
    ~endpoint.native_parser.NArgsZeroOrMore |
    type[~endpoint.native_parser.NArgsOneOrMore] |
    type[~endpoint.native_parser.NArgsZeroOrMore] |
    ~endpoint.native_parser.NArgsModeNumber |
    ~endpoint.native_parser.NArgsMinMax = <function
    NArgsMode.ONE_OR_MORE>, checking_func:
    ~collections.abc.Callable[[~endpoint.native_parser.Argument,
    ~typing.Any], ~typing.Any |
    ~endpoint.native_parser.ArgumentParsingError] | None = None,
    automatically_reorder_arguments: bool = False) -> None**

        Register a new argument specification on the endpoint.

        :Parameters:
            *   **name** – Primary internal argument name.

            *   **alternative_names** – Optional long-form aliases.

            *   **letter** – Optional one-letter short flag.

            *   **types** – Allowed Python types for parsed values.

            *   **default** – Default value when not provided on the
                CLI.

            *   **choices** – Explicit allowed values.

            *   **required** – Whether parsing should fail when
                argument is missing.

            *   **positional_only** – Whether argument can only be
                provided positionally.

            *   **kwarg_only** – Whether argument can only be provided
                as a flag.

            *   **help** – Human-readable help description.

            *   **metavar** – Display name in usage/help output.

            *   **nargs** – Cardinality specification for consumed
                values.

            *   **checking_func** – Optional post-parse validation
                function.

            *   **automatically_reorder_arguments** – Reorder required
                arguments first.

        :Raises:
            **ValueError** – On incompatible argument mode
            combinations.

    **classmethod add_arguments(arguments: list[ArgumentAnalysis]) ->
    Callable**

    **call(args: list[Any], kwargs: dict[str, Any]) -> None**

        Execute the endpoint function with parsed arguments.

        :Parameters:
            *   **args** – Positional call arguments.

            *   **kwargs** – Keyword call arguments.

    **change_argument(name: str, automatically_reorder_arguments: bool
    = False, **kwargs: Unpack[ArgumentChanges]) -> None**

        Modify an existing argument definition.

        :Parameters:
            *   **name** – Name of the argument to update.

            *   **automatically_reorder_arguments** – Reorder required
                arguments first.

            *   **kwargs** – Argument fields to update.

        :Raises:
            **ValueError** – If no argument with ``name`` exists.

    **copy_arguments() -> list[`Argument
    <#endpoint.native_parser.Argument>`_]**

        Return a shallow copy of registered argument definitions.

        :Returns:
            Copy of internal argument list.

    **classmethod from_function(function: Callable, name: str,
    help_str: str = '', snakecase_replacement: str = '-',
    function_argument_ignore_prefix: str = '_',
    ignored_function_arguments: tuple[str, ...] = ('cls', 'self'), *,
    generate_shortforms_and_letters: bool = True, calling_func:
    Callable[[Concatenate[EndpointProtocol, Callable[[P], R], P]], R]
    | None = None, parser: Parser | None = None) -> Self**

        Create an endpoint by analyzing a callable signature.

        :Parameters:
            *   **function** – Source callable used to generate
                arguments.

            *   **name** – Endpoint/program display name.

            *   **help_str** – Explicit help override; inferred when
                empty.

            *   **snakecase_replacement** – Replacement for
                underscores in metavars.

            *   **function_argument_ignore_prefix** – What function
                arguments with prefix should be ignored.

            *   **ignored_function_arguments** – What argument names
                should be ignored.

            *   **generate_shortforms_and_letters** – Whether to
                auto-generate aliases.

            *   **calling_func** – Optional custom invocation wrapper.

            *   **parser** – Optional parser backend implementation.

        :Returns:
            Configured endpoint instance.

    **generate_help(prog: str = 'endpoint', automatic_help_args:
    tuple[str, ...] = ('-?', '-h', '--?', '--help'),
    automatic_help_type: Literal['native', 'argparse'] = 'native',
    width: int | None = None) -> str**

        Render argparse-like help text for this endpoint.

        :Parameters:
            *   **prog** – Program/command name shown in the usage
                line.

            *   **automatic_help_args** – Help tokens shown in usage
                output.

            *   **automatic_help_type** – If positional arguments
                should be under a different header than keyword
                arguments.

            *   **width** – Optional wrapping width; autodetected when
                ``None``.

        :Returns:
            Formatted endpoint help text.

    **get_function() -> None | Callable**

        Returns the function the endpoint will be calling. Can return
        None if no function was set.

    **get_help_str() -> str**

        Return endpoint-level description text.

        :Returns:
            Description used in help rendering.

    **guess_letters_and_shortforms(guess_letters_: bool = True,
    guess_prefix_shortforms_: bool = True, guess_shortforms_: bool =
    True) -> None**

        Populate aliases and optional letters for registered
        arguments.

        :Parameters:
            *   **guess_letters** – Enable single-letter guessing.

            *   **guess_prefix_shortforms** – Enable compact prefix
                alias guessing.

            *   **guess_shortforms** – Enable token-aware shortform
                guessing.

    **parse(arguments: list[str] | None = None, *, skip_first_arg:
    bool = True, automatic_help_args: tuple[str, ...] = ('-?', '-h',
    '--?', '--help'), automatic_help_type: Literal['native',
    'argparse'] = 'native') -> tuple[list[Any], dict[str, Any]]**

        Parse arguments, call endpoint function, and return parsed
        values.

        :Parameters:
            *   **arguments** – Explicit argv list; defaults to
                ``sys.argv``.

            *   **skip_first_arg** – Skip program path in argv.

            *   **automatic_help_args** – Tokens that trigger help
                output.

            *   **automatic_help_type** – If positional arguments
                should be under a different header than keyword
                arguments.

        :Returns:
            Tuple of parsed positional and keyword arguments.

    **set_calling_func(func: Callable | None) -> None**

        Set or clear the custom call wrapper.

        :Parameters:
            **func** – Wrapper callable or ``None`` to disable
            wrapping.

    **set_help_str(help_str: str) -> None**

        Set endpoint-level description text.

        :Parameters:
            **help_str** – Description used in help rendering.

    **to_argparse() -> ArgumentParser**

        Build a standalone ``argparse.ArgumentParser``.

        :Returns:
            Populated argparse parser mirroring this endpoint.

    **to_argparse_endpoint() -> `ArgparseEndpoint
    <#endpoint.endpoints.ArgparseEndpoint>`_**

        Build an `ArgparseEndpoint <#endpoint.ArgparseEndpoint>`_ from
        current argument definitions.

        :Returns:
            Populated `ArgparseEndpoint
            <#endpoint.ArgparseEndpoint>`_.

**class endpoint.NativeParser(enabled_flags:
NativeParserEnabledFlags)**

    Bases: `Parser <#endpoint.native_parser.Parser>`_

    Full-featured deterministic endpoint parser.

    This parser tokenizes CLI text, resolves argument names/aliases,
    applies type fragments, and enforces required/default/nargs
    behavior.

    ``IS_FULLY_FEATURED: bool = True``

    **__init__(enabled_flags: NativeParserEnabledFlags) -> None**

        Initialize parser and fragment instances from enabled flags.

        :Parameters:
            **enabled_flags** – Parser and fragment configuration
            values.

        :Returns:
            None.

    **explain_flag(flag_name: str) -> str**

        Return a human-readable explanation for one parser flag.

        :Parameters:
            **flag_name** – Flag to explain.

        :Returns:
            Description string.

        :Raises:
            **ValueError** – If flag is unknown.

    **list_known_flags() -> dict[str, `type
    <#endpoint.functional.ArgumentAnalysis.type>`_[Any]]**

        Discover runtime-supported flag names and their value types.

        :Returns:
            Flag-name/type mapping.

    **parse_args(args: list[str], arguments: list[Argument],
    endpoint_path: str, endpoint_help_func: Callable[[], str],
    arg_arg: Argument | None = None, kwarg_arg: ArgumentAnalysis |
    None = None) -> tuple[list[Any], dict[str, Any]]**

        Parse CLI tokens against endpoint argument definitions.

        :Parameters:
            *   **args** – Raw CLI token list.

            *   **arguments** – Argument metadata for target endpoint.

            *   **endpoint_path** – Endpoint identifier used in
                diagnostics.

            *   **kwarg_arg** – What is used to parse extra kwargs.

        :Returns:
            Parsed ``(positionals, kwargs)``.

        :Raises:
            `ArgumentParsingError
            <#endpoint.native_parser.ArgumentParsingError>`_ – On
            unrecoverable parse failures.

    ``parsers: dict[`type
    <#endpoint.functional.ArgumentAnalysis.type>`_[E],
    `NativeParserFragment
    <#endpoint.native_parser.NativeParserFragment>`_[E]]``
