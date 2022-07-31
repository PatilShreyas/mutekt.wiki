# Code generation with Mutekt

Assuming the following definition of a state model:

```kotlin 
@GenerateMutableModel
interface NotesState {
    val isLoading: Boolean
    val notes: List<String>
    val error: String?
}
```

Under the hood, Mutekt generates the following code for the above example model.

```kotlin

/**
 * Mutable state model for [NotesState]
 */
public interface MutableNotesState : NotesState, StateFlowable<NotesState> {
    public override var isLoading: Boolean
    public override var notes: List<String>
    public override var error: String?
}

private data class ImmutableNotesState(
    public override val isLoading: Boolean,
    public override val notes: List<String>,
    public override val error: String?,
) : NotesState

private class MutableNotesStateImpl(
    isLoading: Boolean,
    notes: List<String>,
    error: String?,
) : MutableNotesState {
    private val _isLoading: MutableStateFlow<Boolean> = MutableStateFlow(isLoading)

    public override var isLoading: Boolean
        get() = _isLoading.value
        set(`value`) {
            _isLoading.value = value
        }

    private val _notes: MutableStateFlow<List<String>> = MutableStateFlow(notes)

    public override var notes: List<String>
        get() = _notes.value
        set(`value`) {
            _notes.value = value
        }

    private val _error: MutableStateFlow<String?> = MutableStateFlow(error)

    public override var error: String?
        get() = _error.value
        set(`value`) {
            _error.value = value
        }

    private val _immutableStateFlowImpl: StateFlow<NotesState> = object : StateFlow<NotesState> {
        public override val replayCache: List<NotesState> get() = listOf(value)

        public override val `value`: NotesState
            get() = ImmutableNotesState(
                isLoading = _isLoading.value,
                notes = _notes.value,
                error = _error.value,
            )

        public override suspend fun collect(collector: FlowCollector<NotesState>): Nothing = coroutineScope {
            combine(_isLoading, _notes, _error) { params ->
                ImmutableNotesState(
                    isLoading = params[0] as kotlin.Boolean,
                    notes = params[1] as kotlin.collections.List<kotlin.String>,
                    error = params[2] as kotlin.String?,
                )
            }.stateIn(this).collect(collector)
        }
    }
    
    public override fun asStateFlow(): StateFlow<NotesState> = _immutableStateFlowImpl
}

/**
 * Creates an instance of state model [MutableNotesState]
 */
public fun MutableNotesState(
    isLoading: Boolean,
    notes: List<String>,
    error: String?,
): MutableNotesState = MutableNotesStateImpl(isLoading, notes, error)
```