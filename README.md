# Multi-Step-User-Registration
. Design the State (Single Source of Truth)

Everything lives in one state object:

{
  step: 1,
  values: {
    name: "",
    email: "",
    username: "",
    password: ""
  },
  isSubmitted: false
}

⭐ 2. Define Actions

Your reducer must react to these:

UPDATE_FIELD

NEXT_STEP

PREVIOUS_STEP

SUBMIT_FORM

RESET_FORM

⭐ 3. Build the Reducer (PURE + PREDICTABLE)

📌 A reducer receives:

current state

action

returns NEW state (does not mutate)

function reducer(state, action) {
  switch (action.type) {
    case "UPDATE_FIELD":
      return {
        ...state,
        values: {
          ...state.values,
          [action.field]: action.value
        }
      };

    case "NEXT_STEP":
      return { ...state, step: state.step + 1 };

    case "PREVIOUS_STEP":
      return { ...state, step: state.step - 1 };

    case "SUBMIT_FORM":
      return { ...state, isSubmitted: true };

    case "RESET_FORM":
      return initialState;

    default:
      return state;
  }
}

⭐ 4. Full Component

Copy this into a file like:

src/RegistrationForm.jsx

import { useReducer } from "react";

const initialState = {
  step: 1,
  values: {
    name: "",
    email: "",
    username: "",
    password: ""
  },
  isSubmitted: false
};

function reducer(state, action) {
  switch (action.type) {
    case "UPDATE_FIELD":
      return {
        ...state,
        values: {
          ...state.values,
          [action.field]: action.value
        }
      };

    case "NEXT_STEP":
      return { ...state, step: state.step + 1 };

    case "PREVIOUS_STEP":
      return { ...state, step: state.step - 1 };

    case "SUBMIT_FORM":
      return { ...state, isSubmitted: true };

    case "RESET_FORM":
      return initialState;

    default:
      return state;
  }
}

export default function RegistrationForm() {
  const [state, dispatch] = useReducer(reducer, initialState);

  const { step, values, isSubmitted } = state;

  if (isSubmitted) {
    return (
      <div>
        <h2>Form Submitted Successfully 🎉</h2>
        <pre>{JSON.stringify(values, null, 2)}</pre>

        <button onClick={() => dispatch({ type: "RESET_FORM" })}>
          Fill Again
        </button>
      </div>
    );
  }

  return (
    <div style={{ maxWidth: "420px" }}>
      <h2>Step {step} / 3</h2>

      {step === 1 && (
        <>
          <input
            placeholder="Name"
            value={values.name}
            onChange={(e) =>
              dispatch({
                type: "UPDATE_FIELD",
                field: "name",
                value: e.target.value
              })
            }
          />

          <input
            placeholder="Email"
            value={values.email}
            onChange={(e) =>
              dispatch({
                type: "UPDATE_FIELD",
                field: "email",
                value: e.target.value
              })
            }
          />

          <button
            disabled={!values.name || !values.email}
            onClick={() => dispatch({ type: "NEXT_STEP" })}
          >
            Next
          </button>
        </>
      )}

      {step === 2 && (
        <>
          <input
            placeholder="Username"
            value={values.username}
            onChange={(e) =>
              dispatch({
                type: "UPDATE_FIELD",
                field: "username",
                value: e.target.value
              })
            }
          />

          <input
            type="password"
            placeholder="Password"
            value={values.password}
            onChange={(e) =>
              dispatch({
                type: "UPDATE_FIELD",
                field: "password",
                value: e.target.value
              })
            }
          />

          <button onClick={() => dispatch({ type: "PREVIOUS_STEP" })}>
            Back
          </button>

          <button
            disabled={!values.username || !values.password}
            onClick={() => dispatch({ type: "NEXT_STEP" })}
          >
            Next
          </button>
        </>
      )}

      {step === 3 && (
        <>
          <h3>Review Details</h3>

          <pre>{JSON.stringify(values, null, 2)}</pre>

          <button onClick={() => dispatch({ type: "PREVIOUS_STEP" })}>
            Back
          </button>

          <button onClick={() => dispatch({ type: "SUBMIT_FORM" })}>
            Submit
          </button>
        </>
      )}
    </div>
  );
}


Then import into App.jsx:

import RegistrationForm from "./RegistrationForm";

function App() {
  return <RegistrationForm />;
}

export default App;

🎯 What You Demonstrate in This Assignment

✔ Why useReducer is useful
✔ Structured predictable state
✔ Clear action flow:

UI → dispatch(action) → reducer → new state → re-render

🌟 Bonus Ideas (Optional)
✅ 1. Add validation inside reducer

Track:

errors: {}

✅ 2. Disable Next until valid fields

Already partly shown above.

✅ 3. Progress Bar

Example:

<p>Step {state.step} of 3</p>


Or make a visual bar.
